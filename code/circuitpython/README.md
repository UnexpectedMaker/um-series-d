# UM Series[D] CircuitPython firmware - 2026-10-23

The Series[D] board definitions have been PR'd to CircuitPython and will appear in the next CircuitPython release, so while we wait for that, I have provided firmware in the `firmware` folder built against CircuitPython 10.3.1.

## ESP32-S3 boards (UF2)

TinyS3[D], ProS3[D], FeatherS3[D] and EdgeS3[D] ship with CircuitPython and the UF2 bootloader.

To enter the UF2 bootloader, press and release RESET, then when the RGB LED turns purple, press and release BOOT. The EdgeS3[D] has no RGB LED, so press and release BOOT shortly after RESET.

A USB drive will appear, then copy the UF2 for your board onto it. The board restarts into CircuitPython once the copy is done.

- TinyS3[D] - `UM_TINYS3D.uf2`
- ProS3[D] - `UM_PROS3D.uf2`
- FeatherS3[D] - `UM_FEATHERS3D.uf2`
- EdgeS3[D] - `UM_EDGES3D.uf2`

## TinyC6[D] and TinyPICO[D] (.bin)

These boards ship with MicroPython. To switch them to CircuitPython, flash the `.bin` with esptool.

Each `.bin` is the full merged image (bootloader + partition table + app), so it is written at `0x0` on both boards.
Replace `PORT` with your serial port, e.g. `/dev/cu.usbmodem101`.

Erase first, then write.
Instructions below use esptool v5.

### TinyC6[D]

Download mode: hold BOOT while connecting USB.
The board stays in the bootloader after flashing - press RESET to start.

    esptool --chip esp32c6 --port PORT erase-flash
    esptool --chip esp32c6 --port PORT write-flash 0x0 UM_TINYC6D.bin

### TinyPICO[D]

    esptool --chip esp32 --port PORT erase-flash
    esptool --chip esp32 --port PORT write-flash 0x0 UM_TINYPICOD.bin

## Examples

Each board folder (`TinyS3[D]`, `ProS3[D]`, `FeatherS3[D]`, `EdgeS3[D]`, `TinyC6[D]` and `TinyPICO[D]`) has a `code.py`, the board's helper module, and a `lib` folder with the libraries it needs.

To use one, copy `code.py` and the helper module to the root of your board, and copy everything inside the board's `lib` folder to the root of your board as well, so the libraries end up in `/lib`.

On the S3 boards, copy the files to the `CIRCUITPY` drive. TinyC6[D] and TinyPICO[D] have no native USB, so there is no `CIRCUITPY` drive - copy the files with the CircuitPython web workflow or a serial tool such as Thonny.
