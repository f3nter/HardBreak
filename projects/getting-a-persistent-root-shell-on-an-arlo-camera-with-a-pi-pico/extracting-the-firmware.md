# Extracting the Firmware

As there was no way to interact with the chip directly through UART, and JTAG/SWD was also disabled, my best way into the camera was to attack the flash chip directly. It holds the device's entire firmware.

We already know that the ARLO camera uses a Macronix MX35LF2GE4AD flash chip. This is a Serial NAND flash, so it is not supported by the famous [flashrom](https://github.com/flashrom/flashrom) tool. `flashrom` can program NOR flash chips, which do not require NAND-style bad-block management or ECC (error correction) handling during low-level reads and writes.\
One of the best tools to read NAND flash is the XGecu Programmer, such as the [T56](../../hardware-hacking/basics/tools/hardware-tools/chip-readers-and-programmers/xgecu-t56.md). Unfortunately, I do not own an XGecu, so I had to find an alternative: a Raspberry Pi Pico.

### Turning a Raspberry Pi Pico into an SPI Programmer

On GitHub, I found some projects that turn a Raspberry Pi Pico into a NAND flasher, like [this one](https://github.com/bobberdolle1/Pico-Nand-Flasher/tree/main). But most of them looked heavily vibe-coded. This is not bad in general, but I can do that on my own. I do not know the exact prompt the developer used, so it could, for example, only support specific chips or lack OOB (spare area in NAND chips) removal. Hence, I sent the following prompt to Claude Code (Opus 5.5 on “high”):

```
I own a Macronix MX35LF2GE4AD flash chip and need a programmer to read from and write to it.
Please write firmware for my Raspberry Pi Pico WH so I can use it as a NAND programmer.
Please also implement options for the OOB areas and ECC (error correction).
```

I know a lot of people really dislike vibe-coded projects and AI in general, and I do not necessarily disagree. You still have to put a lot of trust in AI and its ability to get things right, and blindly relying on generated code is certainly not without risks. Without a doubt, there is far more skill involved in deeply understanding SPI and NAND, digging into the details, and writing the firmware yourself. But at this point, please allow me to take the shortcut. What would have taken me one or two days of coding, Claude built in a single shot in about 30 minutes, for roughly $5 worth of tokens.\
Sometimes, it's just hard to argue with that kind of productivity.

Here is the script Claude generated, which I used to read out the flash.

<details>

<summary>Python Script to read out SPI NAND Flash using a Raspberry Pi Pico (snand.py)</summary>

```
#!/usr/bin/env python3
"""
snand.py - Host tool for the "Pico SPI-NAND Programmer" firmware.

Examples:
    python snand.py info
    python snand.py read dump.bin
    python snand.py read dump_nooob.bin --no-oob
    python snand.py scan-bad
    python snand.py erase --start-block 10 --blocks 4
    python snand.py write dump.bin --verify
    python snand.py verify dump.bin
    python snand.py strip-oob dump.bin dump_nooob.bin
    python snand.py raw 0F C0 --rx 1          (Get Feature 0xC0)
"""
import argparse
import os
import struct
import sys
import time

try:
    import serial
    from serial.tools import list_ports
except ImportError:
    sys.exit("pyserial is missing. Install with:  python -m pip install pyserial")

USB_VID, USB_PID = 0x2E8A, 0x000A

FEAT_PROTECT = 0xA0
FEAT_CONFIG = 0xB0
FEAT_STATUS = 0xC0

CFG_QE = 0x01
CFG_ECC_EN = 0x10
CFG_OTP_EN = 0x40
PROT_BP_MASK = 0x38

ST_E_FAIL = 0x04
ST_P_FAIL = 0x08
FLAG_TIMEOUT = 0x80

RSP_NAMES = {1: "unknown command", 2: "invalid parameters", 3: "timeout"}


class ProgrammerError(Exception):
    pass


class Geometry:
    def __init__(self, name, page, oob, ppb, blocks, plane_shift=0):
        self.name = name
        self.page = page            # bytes of data area per page
        self.oob = oob              # bytes of spare/OOB area per page
        self.ppb = ppb              # pages per block
        self.blocks = blocks        # total blocks
        self.plane_shift = plane_shift  # 0 = single plane

    @property
    def size(self):
        return self.page * self.ppb * self.blocks

    def __str__(self):
        return (f"{self.name}: {self.blocks} blocks x {self.ppb} pages x "
                f"({self.page}+{self.oob}) bytes = {self.size // (1024 * 1024)} MiB data")


KNOWN_CHIPS = {
    # (manufacturer ID, device ID): geometry
    (0xC2, 0x26): Geometry("Macronix MX35LF2GE4AD", 2048, 64, 64, 2048),
}


# ---------------------------------------------------------------------------
# Helper functions
# ---------------------------------------------------------------------------
def fmt_size(n):
    for unit in ("B", "KiB", "MiB", "GiB"):
        if n < 1024 or unit == "GiB":
            return f"{n:.1f} {unit}" if unit != "B" else f"{int(n)} B"
        n /= 1024.0


class Progress:
    def __init__(self, total, label, as_bytes=True):
        self.total, self.label, self.as_bytes = total, label, as_bytes
        self.done = 0
        self.t0 = time.time()
        self.last = 0.0

    def _fmt(self, v):
        return fmt_size(v) if self.as_bytes else str(int(v))

    def update(self, n, force=False):
        self.done += n
        now = time.time()
        if not force and now - self.last < 0.5:
            return
        self.last = now
        el = max(now - self.t0, 1e-6)
        rate = self.done / el
        eta = int((self.total - self.done) / rate) if rate > 0 else 0
        pct = 100.0 * self.done / self.total if self.total else 100.0
        rate_s = f"{fmt_size(rate)}/s" if self.as_bytes else f"{rate:.1f}/s"
        sys.stderr.write(f"\r{self.label}: {pct:5.1f}%  {self._fmt(self.done)}/{self._fmt(self.total)}"
                         f"  {rate_s}  ETA {eta // 60}:{eta % 60:02d}   ")
        sys.stderr.flush()

    def finish(self):
        self.update(0, force=True)
        sys.stderr.write(f"\n{self.label}: done in {time.time() - self.t0:.1f} s\n")


def confirm(args, msg):
    if args.yes:
        return
    ans = input(f"{msg}\nContinue? [y/N] ")
    if ans.strip().lower() not in ("j", "ja", "y", "yes"):
        sys.exit("Aborted.")


# ---------------------------------------------------------------------------
# Connection to the firmware
# ---------------------------------------------------------------------------
def find_port():
    ports = [p for p in list_ports.comports() if p.vid == USB_VID and p.pid == USB_PID]
    if not ports:
        avail = ", ".join(f"{p.device} ({p.description})" for p in list_ports.comports()) or "none"
        raise ProgrammerError("No Pico with SPI-NAND firmware found. Available ports: " + avail)
    for p in ports:
        try:
            Programmer(p.device).close()
            return p.device
        except (ProgrammerError, serial.SerialException):
            continue
    raise ProgrammerError("Pico found, but no response to ping. Specify with --port COMx?")


class Programmer:
    def __init__(self, port):
        self.port = port
        self.s = serial.Serial(port, 115200, timeout=5, write_timeout=30)
        if hasattr(self.s, "set_buffer_size"):
            try:
                self.s.set_buffer_size(rx_size=1 << 20, tx_size=1 << 16)
            except Exception:
                pass
        self.s.dtr = True
        self._sync()

    def close(self):
        try:
            self.s.close()
        except Exception:
            pass

    def __enter__(self):
        return self

    def __exit__(self, *exc):
        self.close()

    # -- Protocol -----------------------------------------------------------
    def _read(self, n):
        data = self.s.read(n)
        if len(data) != n:
            raise ProgrammerError(f"Timeout: only {len(data)} of {n} bytes received")
        return data

    def _expect_ok(self):
        st = self._read(1)[0]
        if st != 0:
            raise ProgrammerError(f"Firmware reports error 0x{st:02X} ({RSP_NAMES.get(st, '?')})")

    def _sync(self):
        old_timeout = self.s.timeout
        try:
            for _ in range(5):
                time.sleep(0.1)
                self.s.reset_input_buffer()
                self.s.write(b"\x00" * 32)   # NOPs, terminate any half commands
                time.sleep(0.15)
                self.s.reset_input_buffer()
                self.s.timeout = 1
                self.s.write(b"P")
                if self.s.read(7) == b"\x00SNAND1":
                    return
            raise ProgrammerError(f"No valid response from the firmware on {self.port}")
        finally:
            self.s.timeout = old_timeout

    # -- Commands -----------------------------------------------------------
    def set_clock(self, hz):
        self.s.write(b"C" + struct.pack("<I", hz))
        self._expect_ok()
        return struct.unpack("<I", self._read(4))[0]

    def read_id(self):
        self.s.write(b"I")
        self._expect_ok()
        return self._read(4)

    def reset(self):
        self.s.write(b"X")
        st, reg = self._read(2)
        if st != 0:
            raise ProgrammerError("Chip reset: timeout (chip not responding / OIP stays set)")
        return reg

    def get_feature(self, addr):
        self.s.write(b"G" + bytes([addr]))
        self._expect_ok()
        return self._read(1)[0]

    def set_feature(self, addr, val):
        self.s.write(b"S" + bytes([addr, val]))
        self._expect_ok()
        return self._read(1)[0]

    def raw(self, tx, rxlen):
        self.s.write(b"T" + struct.pack("<HH", len(tx), rxlen) + bytes(tx))
        self._expect_ok()
        return self._read(rxlen) if rxlen else b""

    def read_pages(self, row, count, col, length, plane_shift, chunk=32):
        """Generator: yields (flags, data) per page. Must be iterated completely."""
        self.s.write(b"r" + struct.pack("<IIHHB", row, count, col, length, plane_shift))
        self._expect_ok()
        rec = 1 + length
        left = count
        while left:
            n = min(left, chunk)
            buf = self._read(rec * n)
            for i in range(n):
                o = i * rec
                yield buf[o], buf[o + 1:o + rec]
            left -= n

    def write_pages(self, row, pages, col, length, plane_shift):
        """pages: list of bytes (program) or None (skip). Returns flags per page."""
        count = len(pages)
        self.s.write(b"w" + struct.pack("<IIHHB", row, count, col, length, plane_shift))
        self._expect_ok()
        results = []
        for p in pages:
            if p is None:
                self.s.write(b"\x00")
            else:
                if len(p) != length:
                    raise ValueError("Page length does not match")
                self.s.write(b"\x01" + p)
            waiting = self.s.in_waiting
            if waiting:
                results.extend(self.s.read(min(waiting, count - len(results))))
        while len(results) < count:
            results.extend(self._read(count - len(results)))
        return results

    def erase_block(self, row, ppb):
        self.s.write(b"e" + struct.pack("<IIH", row, 1, ppb))
        self._expect_ok()
        return self._read(1)[0]


# ---------------------------------------------------------------------------
# Chip logic
# ---------------------------------------------------------------------------
def parse_geometry(text):
    parts = [int(x, 0) for x in text.split(",")]
    if len(parts) not in (4, 5):
        raise ProgrammerError("--geometry expects PAGE,OOB,PAGES_PER_BLOCK,BLOCKS[,PLANE_SHIFT]")
    return Geometry("custom", *parts)


def detect_geometry(chip_id, override):
    if override:
        return parse_geometry(override)
    if chip_id in (b"\xff" * 4, b"\x00" * 4):
        raise ProgrammerError(f"No chip detected (ID {chip_id.hex(' ').upper()}). "
                              "Check wiring, 3.3 V and GND.")
    geo = KNOWN_CHIPS.get((chip_id[0], chip_id[1]))
    if geo is None:
        raise ProgrammerError(f"Unknown ID {chip_id.hex(' ').upper()}. Specify geometry with --geometry, "
                              "e.g. --geometry 2048,64,64,2048")
    return geo


def open_chip(args):
    port = args.port or find_port()
    prog = Programmer(port)
    try:
        hz = prog.set_clock(int(args.speed * 1e6))
        prog.reset()
        chip_id = prog.read_id()
        geo = detect_geometry(chip_id, args.geometry)
    except Exception:
        prog.close()
        raise
    print(f"Port {port}, SPI {hz / 1e6:.2f} MHz, ID {chip_id.hex(' ').upper()}")
    print(geo)
    return prog, geo


def set_ecc(prog, enable):
    cfg = prog.get_feature(FEAT_CONFIG)
    new = cfg & ~CFG_OTP_EN               # never accidentally touch the OTP area
    new = (new | CFG_ECC_EN) if enable else (new & ~CFG_ECC_EN)
    if new != cfg:
        rb = prog.set_feature(FEAT_CONFIG, new)
        if (rb ^ new) & (CFG_ECC_EN | CFG_OTP_EN):
            raise ProgrammerError(f"Configuration register could not be set (0x{rb:02X})")
    print(f"Internal ECC: {'ON' if enable else 'OFF'}")


def unlock(prog):
    rb = prog.set_feature(FEAT_PROTECT, 0x00)
    if rb & PROT_BP_MASK:
        raise ProgrammerError(f"Block write protection cannot be lifted (0x{rb:02X}). WP# on HIGH?")


def block_is_bad(prog, geo, block):
    """Factory marker: first spare byte of the 1st or 2nd page of the block != 0xFF."""
    res = list(prog.read_pages(block * geo.ppb, 2, geo.page, 1, geo.plane_shift))
    return any(data[0] != 0xFF for _, data in res)


def scan_bad(prog, geo, blocks, label="Bad block scan"):
    bad = []
    pr = Progress(len(blocks), label, as_bytes=False)
    for b in blocks:
        if block_is_bad(prog, geo, b):
            bad.append(b)
        pr.update(1)
    pr.finish()
    return bad


def block_range(args, geo):
    start = args.start_block
    count = args.blocks if args.blocks is not None else geo.blocks - start
    if start < 0 or count <= 0 or start + count > geo.blocks:
        raise ProgrammerError(f"Invalid block range {start}..{start + count - 1} (chip has {geo.blocks})")
    return start, count


def ecc_state(flags):
    if flags & FLAG_TIMEOUT:
        return "timeout"
    e = (flags >> 4) & 3
    return {0: "ok", 1: "corrected", 2: "uncorrectable", 3: "corrected"}[e]


def page_split(data, rec_len, ppb):
    return [data[i * rec_len:(i + 1) * rec_len] for i in range(ppb)]


def src_block_marked_bad(pages, geo, rec_len):
    if rec_len == geo.page:
        return False
    return any(p[geo.page] != 0xFF for p in pages[:2])


# ---------------------------------------------------------------------------
# Subcommands
# ---------------------------------------------------------------------------
def cmd_info(args):
    prog, geo = open_chip(args)
    with prog:
        a0 = prog.get_feature(FEAT_PROTECT)
        b0 = prog.get_feature(FEAT_CONFIG)
        c0 = prog.get_feature(FEAT_STATUS)
        print(f"Feature A0 (protection) = 0x{a0:02X}  -> {'blocks locked' if a0 & PROT_BP_MASK else 'unlocked'}")
        print(f"Feature B0 (config)  = 0x{b0:02X}  -> ECC {'on' if b0 & CFG_ECC_EN else 'off'}, "
              f"QE {'on' if b0 & CFG_QE else 'off'}, OTP mode {'ON' if b0 & CFG_OTP_EN else 'off'}")
        print(f"Feature C0 (status)  = 0x{c0:02X}")


def cmd_read(args):
    prog, geo = open_chip(args)
    with prog:
        set_ecc(prog, args.ecc == "on")
        b0, nb = block_range(args, geo)
        length = geo.page if args.no_oob else geo.page + geo.oob
        pages = nb * geo.ppb
        corrected, uncorrectable, timeouts = 0, [], []
        pr = Progress(pages * length, "Reading")
        with open(args.file, "wb") as f:
            for i, (flags, data) in enumerate(prog.read_pages(b0 * geo.ppb, pages, 0, length, geo.plane_shift)):
                f.write(data)
                st = ecc_state(flags)
                if st == "corrected":
                    corrected += 1
                elif st == "uncorrectable":
                    uncorrectable.append(b0 * geo.ppb + i)
                elif st == "timeout":
                    timeouts.append(b0 * geo.ppb + i)
                pr.update(length)
        pr.finish()
        print(f"Saved: {args.file} ({fmt_size(pages * length)}, "
              f"{'without' if args.no_oob else 'with'} OOB, blocks {b0}..{b0 + nb - 1})")
        if args.ecc == "on":
            print(f"ECC: {corrected} pages corrected, {len(uncorrectable)} pages NOT correctable")
            if uncorrectable:
                print("  Uncorrectable pages (block/page): " +
                      ", ".join(f"{p // geo.ppb}/{p % geo.ppb}" for p in uncorrectable[:30]) +
                      (" ..." if len(uncorrectable) > 30 else ""))
        if timeouts:
            print(f"WARNING: {len(timeouts)} pages with timeout (chip not ready)")


def cmd_scan_bad(args):
    prog, geo = open_chip(args)
    with prog:
        set_ecc(prog, True)
        b0, nb = block_range(args, geo)
        bad = scan_bad(prog, geo, range(b0, b0 + nb))
        print(f"{len(bad)} bad blocks" + (": " + ", ".join(map(str, bad)) if bad else ""))


def cmd_erase(args):
    prog, geo = open_chip(args)
    with prog:
        b0, nb = block_range(args, geo)
        set_ecc(prog, True)
        bad = set() if args.include_bad else set(scan_bad(prog, geo, range(b0, b0 + nb)))
        if bad:
            print(f"{len(bad)} bad blocks will be skipped: {sorted(bad)}")
        if args.include_bad:
            print("ATTENTION: --include-bad also erases the factory bad-block markers!")
        confirm(args, f"Blocks {b0}..{b0 + nb - 1} will be ERASED.")
        unlock(prog)
        failed = []
        pr = Progress(nb, "Erasing", as_bytes=False)
        for b in range(b0, b0 + nb):
            if b not in bad:
                fl = prog.erase_block(b * geo.ppb, geo.ppb)
                if fl & (ST_E_FAIL | FLAG_TIMEOUT):
                    failed.append(b)
            pr.update(1)
        pr.finish()
        print("Erase OK" if not failed else f"ERROR erasing block(s): {failed}")


def cmd_write(args):
    size = os.path.getsize(args.file)
    prog, geo = open_chip(args)
    with prog:
        rec_len = geo.page if args.no_oob else geo.page + geo.oob
        if size % rec_len:
            raise ProgrammerError(f"File size {size} is not a multiple of {rec_len} bytes "
                                  f"({'without' if args.no_oob else 'with'} OOB). Forgot --no-oob / too much?")
        block_bytes = geo.ppb * rec_len
        n_src = (size + block_bytes - 1) // block_bytes
        b0 = args.start_block
        set_ecc(prog, args.ecc == "on")

        # Plan target blocks
        if args.bad_blocks == "shift":
            limit = geo.blocks
        else:
            limit = b0 + n_src
        if b0 + n_src > geo.blocks:
            raise ProgrammerError(f"File ({n_src} blocks) does not fit in the chip starting at block {b0}")
        bad = set(scan_bad(prog, geo, range(b0, limit)))
        plan = []  # (target block, source block)
        if args.bad_blocks == "shift":
            tb = b0
            for si in range(n_src):
                while tb < geo.blocks and tb in bad:
                    tb += 1
                if tb >= geo.blocks:
                    raise ProgrammerError("Not enough good blocks for the file")
                plan.append((tb, si))
                tb += 1
        else:
            bad_in_range = sorted(b for b in bad if b < b0 + n_src)
            if bad_in_range and args.bad_blocks == "abort":
                raise ProgrammerError(f"Bad blocks in target range: {bad_in_range}. "
                                      "Restart with --bad-blocks skip (discard the data of these blocks) or "
                                      "--bad-blocks shift (move to the next good block).")
            plan = [(b0 + si, si) for si in range(n_src) if (b0 + si) not in bad]
        last = plan[-1][0] if plan else b0
        confirm(args, f"{args.file} ({fmt_size(size)}, {'without' if args.no_oob else 'with'} OOB) will be written to "
                      f"blocks {b0}..{last}. Existing data there will be lost.")
        unlock(prog)

        erase_fail, prog_fail, verify_fail, verify_oob_diff, src_bad = [], [], [], [], []
        pr = Progress(len(plan) * block_bytes, "Writing")
        with open(args.file, "rb") as f:
            for tb, si in plan:
                f.seek(si * block_bytes)
                chunk = f.read(block_bytes)
                chunk += b"\xff" * (block_bytes - len(chunk))
                pages = page_split(chunk, rec_len, geo.ppb)

                if not args.no_erase:
                    fl = prog.erase_block(tb * geo.ppb, geo.ppb)
                    if fl & (ST_E_FAIL | FLAG_TIMEOUT):
                        erase_fail.append(tb)
                        pr.update(block_bytes)
                        continue

                if src_block_marked_bad(pages, geo, rec_len):
                    # Block was marked bad in the source chip -> do not copy,
                    # otherwise a good block in the target would be marked "bad".
                    src_bad.append(si)
                    pr.update(block_bytes)
                    continue

                to_write = [None if p.count(0xFF) == len(p) else p for p in pages]
                if any(p is not None for p in to_write):
                    flags = prog.write_pages(tb * geo.ppb, to_write, 0, rec_len, geo.plane_shift)
                    for pi, fl in enumerate(flags):
                        if fl & (ST_P_FAIL | FLAG_TIMEOUT):
                            prog_fail.append((tb, pi))

                if args.verify:
                    readback = list(prog.read_pages(tb * geo.ppb, geo.ppb, 0, rec_len, geo.plane_shift))
                    for pi, ((fl, got), exp) in enumerate(zip(readback, pages)):
                        if got[:geo.page] != exp[:geo.page] or ecc_state(fl) == "uncorrectable":
                            verify_fail.append((tb, pi))
                        elif got != exp:
                            verify_oob_diff.append((tb, pi))
                pr.update(block_bytes)
        pr.finish()

        if src_bad:
            print(f"Note: {len(src_bad)} source blocks were marked bad and were not written: "
                  f"{src_bad[:20]}{' ...' if len(src_bad) > 20 else ''}")
        if erase_fail:
            print(f"ERROR: erase failed in block(s) {erase_fail}")
        if prog_fail:
            print(f"ERROR: programming failed (block/page): {prog_fail[:20]}")
        if args.verify:
            print(f"Verify: {len(verify_fail)} pages with differing data" +
                  (f" (first: {verify_fail[:10]})" if verify_fail else ""))
            if verify_oob_diff:
                print(f"        {len(verify_oob_diff)} pages differ only in the OOB area "
                      "(normal with internal ECC active, if the chip stores parity bits there)")
        if not (erase_fail or prog_fail or verify_fail):
            print("Write successful.")


def cmd_verify(args):
    size = os.path.getsize(args.file)
    prog, geo = open_chip(args)
    with prog:
        set_ecc(prog, args.ecc == "on")
        rec_len = geo.page if args.no_oob else geo.page + geo.oob
        if size % rec_len:
            raise ProgrammerError(f"File size is not a multiple of {rec_len} bytes")
        pages = size // rec_len
        row0 = args.start_block * geo.ppb
        if row0 + pages > geo.blocks * geo.ppb:
            raise ProgrammerError("File is larger than the chip from the start block")
        diff, oob_diff = [], []
        pr = Progress(size, "Verify")
        with open(args.file, "rb") as f:
            for i, (fl, got) in enumerate(prog.read_pages(row0, pages, 0, rec_len, geo.plane_shift)):
                exp = f.read(rec_len)
                if got[:geo.page] != exp[:geo.page]:
                    diff.append(row0 + i)
                elif got != exp:
                    oob_diff.append(row0 + i)
                pr.update(rec_len)
        pr.finish()
        print(f"{len(diff)} pages with differing data, {len(oob_diff)} differ only in OOB")
        if diff:
            print("First differences (block/page): " +
                  ", ".join(f"{p // geo.ppb}/{p % geo.ppb}" for p in diff[:20]))
        else:
            print("Data area identical.")


def cmd_strip_oob(args):
    rec = args.page + args.oob
    size = os.path.getsize(args.infile)
    if size % rec:
        sys.exit(f"File size is not a multiple of {rec}")
    with open(args.infile, "rb") as fi, open(args.outfile, "wb") as fo:
        while True:
            r = fi.read(rec * 256)
            if not r:
                break
            for o in range(0, len(r), rec):
                fo.write(r[o:o + args.page])
    print(f"{args.outfile}: {fmt_size(size // rec * args.page)} (OOB removed)")


def cmd_raw(args):
    tx = bytes(int(x, 16) for x in args.tx)
    port = args.port or find_port()
    with Programmer(port) as prog:
        prog.set_clock(int(args.speed * 1e6))
        rx = prog.raw(tx, args.rx)
        print("RX: " + (rx.hex(" ").upper() if rx else "(nothing)"))


# ---------------------------------------------------------------------------
def main():
    common = argparse.ArgumentParser(add_help=False)
    common.add_argument("--port", help="COM port (default: auto-detect)")
    common.add_argument("--speed", type=float, default=10.0, help="SPI clock in MHz (default 10)")
    common.add_argument("--geometry", help="Geometry manually: PAGE,OOB,PAGES_PER_BLOCK,BLOCKS[,PLANE_SHIFT]")
    common.add_argument("-y", "--yes", action="store_true", help="No confirmation prompt on erase/write")

    rng = argparse.ArgumentParser(add_help=False)
    rng.add_argument("--start-block", type=int, default=0)
    rng.add_argument("--blocks", type=int, default=None, help="Number of blocks (default: to end of chip)")

    ecc = argparse.ArgumentParser(add_help=False)
    ecc.add_argument("--ecc", choices=["on", "off"], default="on", help="Chip's internal ECC (default: on)")

    layout = argparse.ArgumentParser(add_help=False)
    layout.add_argument("--no-oob", action="store_true", help="Data area only (without spare/OOB)")

    ap = argparse.ArgumentParser(description="Pico SPI-NAND Programmer")
    sub = ap.add_subparsers(dest="cmd", required=True)

    sub.add_parser("info", parents=[common], help="Show chip ID and registers").set_defaults(fn=cmd_info)

    p = sub.add_parser("read", parents=[common, rng, ecc, layout], help="Read out the chip")
    p.add_argument("file")
    p.set_defaults(fn=cmd_read)

    p = sub.add_parser("scan-bad", parents=[common, rng], help="List bad blocks")
    p.set_defaults(fn=cmd_scan_bad)

    p = sub.add_parser("erase", parents=[common, rng], help="Erase blocks")
    p.add_argument("--include-bad", action="store_true", help="Also erase bad blocks (NOT recommended)")
    p.set_defaults(fn=cmd_erase)

    p = sub.add_parser("write", parents=[common, ecc, layout], help="Write a file to the chip")
    p.add_argument("file")
    p.add_argument("--start-block", type=int, default=0)
    p.add_argument("--bad-blocks", choices=["abort", "skip", "shift"], default="abort",
                   help="Handling of bad blocks in the target (default: abort)")
    p.add_argument("--no-erase", action="store_true", help="Do not erase beforehand")
    p.add_argument("--verify", action="store_true", help="Read back and compare after each block")
    p.set_defaults(fn=cmd_write)

    p = sub.add_parser("verify", parents=[common, ecc, layout], help="Compare the chip with a file")
    p.add_argument("file")
    p.add_argument("--start-block", type=int, default=0)
    p.set_defaults(fn=cmd_verify)

    p = sub.add_parser("strip-oob", help="Remove OOB from a dump (offline)")
    p.add_argument("infile")
    p.add_argument("outfile")
    p.add_argument("--page", type=int, default=2048)
    p.add_argument("--oob", type=int, default=64)
    p.set_defaults(fn=cmd_strip_oob)

    p = sub.add_parser("raw", parents=[common], help="Raw SPI transaction (hex bytes)")
    p.add_argument("tx", nargs="+", help="bytes to send in hex, e.g. 0F C0")
    p.add_argument("--rx", type=int, default=0, help="Number of bytes to read")
    p.set_defaults(fn=cmd_raw)

    args = ap.parse_args()
    try:
        args.fn(args)
    except ProgrammerError as e:
        sys.exit(f"\nError: {e}")
    except serial.SerialException as e:
        sys.exit(f"\nSerial error: {e}")
    except KeyboardInterrupt:
        sys.exit("\nAborted.")


if __name__ == "__main__":
    main()

```

</details>

Claude also provided a firmware image, which I then flashed onto the Pico:

{% file src="../../.gitbook/assets/pico_snand.uf2" %}

After flashing the Pico it was time to connect the probes to the flash chip.&#x20;

The flash uses the default SPI pinout:

<figure><img src="../../.gitbook/assets/image (93).png" alt="" width="196"><figcaption><p>SPI Pinout</p></figcaption></figure>

Unfortunately, I only own four PCBite probes (why are they so expensive? :/), so I had to find a way to connect to the flash chip's eight pins. Luckily, the WP and HOLD pins are not always needed, so I left them unconnected. This is generally not a good idea, but you may be able to read from and write to the chip without connecting them to the programmer. Furthermore, GND and VCC are often more accessible elsewhere on a PCB, such as on larger capacitors. There, I could use clamps rather than PCBite probes. My final setup looked something like this: I connected CS#, MISO, MOSI, and SCLK using PCBites, and GND and VCC using clamps.

<figure><img src="../../.gitbook/assets/image (94).png" alt="" width="341"><figcaption><p>Probes connected to the NAND flash</p></figcaption></figure>

The firmware uses the following pin mapping. In my setup, NAND pins 3 and 7 (WP# and HOLD#) were left unconnected:

<figure><img src="../../.gitbook/assets/image (123).png" alt="" width="375"><figcaption><p>Firmware pinout</p></figcaption></figure>

Here is a top view of the entire setup:

<figure><img src="../../.gitbook/assets/image (95).png" alt="" width="375"><figcaption><p>Top view of setup</p></figcaption></figure>



Now came the moment of truth. I connected the Pico to my PC and tried to read the chip's ID. (Note: Do not power on the camera while reading from or writing to the flash, as this may interfere with communication.)

<figure><img src="../../.gitbook/assets/image (100).png" alt=""><figcaption></figcaption></figure>

Great! We were able to read out the chip. Note: You cannot always read a chip while it is still connected to the PCB. Powering the NAND can power the whole board, including the main SoC. The SoC will likely try to interact with the NAND flash on the same bus. This often causes faulty communication and an unusable dump. In this case, we got lucky and it worked. Otherwise, we would have had to desolder the NAND from the PCB and read it separately, which would have caused a lot of extra work.

The next step is to dump the entire chip.

<figure><img src="../../.gitbook/assets/image (101).png" alt=""><figcaption></figcaption></figure>

Now we have the dump! Note: It took about 15 minutes to dump the entire 256 MB, so the Pico is rather slow. Still, I was impressed that we could extract the entire flash with €6 worth of hardware and one Claude Code prompt. Next, we need to strip the OOB parts to get a clean dump, which we can analyze with tools like binwalk.

<figure><img src="../../.gitbook/assets/image (102).png" alt=""><figcaption></figcaption></figure>

I would always recommend doing a second dump and comparing the dumps to find any differences or errors. On Windows, you can do this easily using the `fc` command:

* `fc /b dump.bin dump2.bin`

If no differences appear, that is a good sign that the dumps are good. We can continue extracting the root filesystem from the raw flash dump.

## Extracting the Root Filesystem

The first thing to check after dumping a memory chip is whether its content is encrypted. Let's see whether [binwalk](../../hardware-hacking/basics/tools/software-tools/binwalk.md) can identify any signatures in the dump:

```
└─$ binwalk3 dump_clean.bin                                                                
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
DECIMAL                            HEXADECIMAL                        DESCRIPTION
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
380080                             0x5CCB0                            CRC32 polynomial table, little endian
447800                             0x6D538                            Device tree blob (DTB), version: 17, CPU ID: 0, total size: 4990 bytes
786432                             0xC0000                            Device tree blob (DTB), version: 17, CPU ID: 0, total size: 2560 bytes
791040                             0xC1200                            LZMA compressed data, properties: 0x5D, dictionary size: 67108864 bytes, compressed size: 263450 bytes, uncompressed size: -1 bytes
1054720                            0x101800                           LZMA compressed data, properties: 0x5D, dictionary size: 67108864 bytes, compressed size: 171424 bytes, uncompressed size: -1 bytes
1226240                            0x12B600                           Device tree blob (DTB), version: 17, CPU ID: 0, total size: 7852 bytes
2097152                            0x200000                           Device tree blob (DTB), version: 17, CPU ID: 0, total size: 2560 bytes
2101760                            0x201200                           Device tree blob (DTB), version: 17, CPU ID: 0, total size: 37114 bytes
2149409                            0x20CC21                           XZ compressed data, total size: 2476776 bytes
4626432                            0x469800                           gzip compressed data, operating system: Unix, timestamp: 1970-01-01 00:00:00, total size: 3231926 bytes
7860736                            0x77F200                           Device tree blob (DTB), version: 17, CPU ID: 0, total size: 37114 bytes
9437184                            0x900000                           UBI image, version: 1, image size: 61603840 bytes
71041024                           0x43C0000                          UBI image, version: 1, image size: 20054016 bytes
91095040                           0x56E0000                          UBI image, version: 1, image size: 19267584 bytes
110362624                          0x6940000                          UBI image, version: 1, image size: 16515072 bytes
126877696                          0x7900000                          UBI image, version: 1, image size: 14286848 bytes
...
259915776                          0xF7E0000                          UBI image, version: 1, image size: 8519680 bytes
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Analyzed 1 file for 85 file signatures (187 magic patterns) in 1.2 seconds

```

This is a good sign: we identified several UBI headers, so the dump is likely not encrypted and we can potentially extract it. At offset `0x900000`, we see a large UBI image, which is likely the root filesystem.

Next, we need to run several commands to extract the root filesystem. This lets us inspect the files stored on the camera.

1. Extract the UBI image at `0x900000` from the dump to a separate file:
   1.

       <figure><img src="../../.gitbook/assets/Screenshot 2026-12-06 171954.png" alt=""><figcaption></figcaption></figure>
2. Extract the UBI volume payload
   1. mkdir -p rootfs\_extract && ubireader\_extract\_images -o rootfs\_extract rootfs.ubi
3. Extract the SquashFS image (ubireader names it .ubifs, but it is SquashFS)
   1.

       <figure><img src="../../.gitbook/assets/image (105).png" alt=""><figcaption></figcaption></figure>
4. Great! Now we extracted the entire root filesystem and can analyze all its files. For example, the `/etc/shadow` file:
   1.

       <figure><img src="../../.gitbook/assets/image (117).png" alt=""><figcaption></figcaption></figure>

Next, we can continue with [Analyzing Boot Sequence.](analyzing-boot-sequence.md)
