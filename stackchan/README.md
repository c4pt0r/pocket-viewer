# StackChan

pocket-viewer can use an [M5Stack StackChan](https://docs.m5stack.com/en/StackChan) instead of the Pocket 3. The robot's head camera becomes the video, and its two servos become the gimbal, so the plugins work unchanged: face-follow turns the robot's head to keep you in frame, and the interpreter puts subtitles over its view.

```sh
./pocket-viewer -d stackchan                           # the StackChan on USB
./pocket-viewer -d stackchan -p plugins/bin/face-follow
./pocket-viewer -d stackchan -a none                   # video only, no microphone
```

The robot runs its own firmware, [`firmware/stackchan-cam`](firmware/stackchan-cam/stackchan-cam.ino), and is plugged into the Mac with the USB-C port on its body. Over that cable it sends JPEG frames and its head angles, and takes move commands back; there is nothing to configure. Heavy work (face detection, speech, translation) stays on the Mac. Audio comes from a Mac input (`-a`, default the system input); the robot's microphones are not used.

## What differs from the Pocket 3

| | Pocket 3 | StackChan |
|---|---|---|
| Video | up to 4K30 | 320×240 at about 10 fps (the robot's JPEG encoder is the limit) |
| Pan | −35…215° | −128…128° (+ turns right) |
| Tilt | ±90° | 5…85° (+ up) |
| Zoom, roll | yes | no (zoom stays 100) |
| Field of view | ~95° × 53° | ~41° × 31°, or as measured by [calibrate](#calibration); sent to plugins as `state.fov` |
| Moves | glide at ~8°/s | about 1 s; the servos stop 1–2° short, which counts as arrived once still |
| Recording | raw frames to ffmpeg | its JPEG frames to ffmpeg, at a steady 15 fps |

## Setup

Flashing replaces the factory firmware (AI agent, app control). **Back up first**, so you can put the factory firmware back exactly as it was. Install [arduino-cli](https://arduino.github.io/arduino-cli/) and [uv](https://docs.astral.sh/uv/) (it runs esptool), plug the StackChan in, and press its power button if the screen is off:

```sh
brew install arduino-cli uv
stackchan/backup-flash.sh ~/Documents/stackchan-factory.bin   # 16 MB, about a minute
stackchan/flash.sh
make
./pocket-viewer -d stackchan -p plugins/bin/face-follow
```

The backup holds the factory firmware's saved Wi-Fi passwords and account data. Keep it private, and out of this repository.

The first `flash.sh` installs the pinned ESP32 core and libraries ([`build-firmware.sh`](build-firmware.sh)) into `stackchan/firmware/.arduino`. That is about 1.7 GB to download and 6 GB on disk, because the ESP32 core ships compilers for every ESP32 chip. It stays inside the repository and leaves any global Arduino setup alone; delete the folder to reclaim the space. Arduino's `ctags` for macOS is Intel-only, so on Apple silicon without Rosetta the script builds the same version from source (needs the Xcode command-line tools). Flashing leaves NVS alone, so the servo calibration survives. Once running stackchan-cam, the robot's screen says *waiting for the Mac (USB)*. While pocket-viewer runs, it shows a pair of WALL-E-like eyes instead: they look where the head is turning, glance about while it is still, blink, and smile ^_^ when it comes to rest after a turn.

To go back to the factory firmware:

```sh
stackchan/restore-factory.sh ~/Documents/stackchan-factory.bin
```

M5Burner can also install the current official firmware: search for StackChan, then choose *Burn*.

## Calibration

The field of view (41° × 31°) and the head's directions were measured on one robot. To measure yours:

```sh
./pocket-viewer -d stackchan -p plugins/bin/calibrate
```

Point the robot at a still scene with some texture, such as a bookshelf, and stay out of view while it runs (about a minute). It turns the head ±15° left and right and ±12° up and down from where it is, measures how far the picture moves each time (cross-correlation, to a fraction of a pixel), and works out the field of view from the angles the servos report. The HUD shows the result, and it is saved to `~/.config/pocket-viewer/stackchan.json`. pocket-viewer reads that file at once, without a restart, and sends it to plugins as `state.fov`, so face-follow and tracker aim with it. If the steps disagree by more than 15%, because someone walked through or the scene was blank, nothing is saved; try again. `--dry-run` measures without saving, and `--shots DIR` keeps each step's picture. It also reports how far short of their targets the servos stop. Delete the file to go back to the built-in values.

The servos' zero points are a different calibration: they live in the robot's NVS, set by the factory firmware, and are not changed here.

## Your camera on its screen

Someone viewing pocket-viewer's page can put their own camera on the robot's screen, live, so the robot shows who is talking through it. It is off until a viewer turns it on: in the settings panel (right-click, or ☰), under *StackChan screen*, tick *Show my camera on the robot's screen*, and allow the camera when the browser asks. A small view of what is being sent appears in the top-left corner. Untick it, or close the page, and the robot goes back to its status screen.

Browsers allow the camera only on https or on localhost. From another machine, start pocket-viewer with `--host 0.0.0.0 --tls` and open `https://<this Mac's address>:8642/`. The certificate is self-signed, so the browser warns the first time; accept it to go on. Anyone who can open the page can also steer the robot and see through it: there is no password.

```sh
./pocket-viewer -d stackchan --host 0.0.0.0 --tls
```

This needs firmware version 2 (`stackchan-cam 2`). With older firmware, the panel says to update it: run `stackchan/flash.sh` again. The browser sends about 10 pictures a second, cropped to fill the 320×240 screen. pocket-viewer re-encodes each one as a baseline JPEG, which is what the robot's decoder takes, and sends the newest one whenever the link is free. One camera is shown at a time: when a second viewer turns it on, the first one's turns off.

## When it stops sending pictures

Powered from a port that cannot supply enough current, such as a Raspberry Pi 3's on a weak power supply (`vcgencmd get_throttled` shows under-voltage), the robot can get stuck sending the same flat dark frame, or drop off USB altogether. Restarting the chip does not help, because the camera keeps its power; cutting the USB power for a few seconds does. If the computer can switch its USB ports' power ([uhubctl](https://github.com/mvp/uhubctl)), let pocket-viewer do it from the page:

```sh
# Find the hub and port the robot is on.
sudo uhubctl
# Let this user power-cycle that port, and nothing else, without a password.
echo "$USER ALL=(root) NOPASSWD: /usr/sbin/uhubctl -l 1-1 -p 2 -a cycle -d 5" | sudo tee /etc/sudoers.d/pocket-viewer-reconnect
./pocket-viewer -d stackchan --host 0.0.0.0 --tls --reconnect "sudo -n /usr/sbin/uhubctl -l 1-1 -p 2 -a cycle -d 5"
```

The settings panel then has a *Reconnect camera* button, and one also appears over the video while it is not coming through. It runs the command, one at a time, and says how it went; pocket-viewer finds the robot again by itself once it is back. On a Raspberry Pi 3 the four USB ports switch together; the Ethernet port and Wi-Fi stay on. Like the rest of the page, anyone who can open it can press the button.

## How it works

- **Video.** The GC0308 camera delivers RGB565 frames. One task on the robot encodes them to JPEG, and another sends the newest JPEG over USB, so a slow link drops frames rather than adding delay. pocket-viewer passes each JPEG on as it is: to the browser, to snapshots and recordings, and, decoded, to plugins. Frames are stamped on arrival, on the clock that audio uses too.
- **USB.** The firmware runs the chip's USB in USB-OTG mode (TinyUSB CDC). The built-in USB-Serial-JTAG port managed only about 30 KB/s (2 fps). esptool cannot reset TinyUSB by itself, so [`bootloader-port.sh`](bootloader-port.sh) opens the port at 1200 baud. That reboots the robot into its ROM bootloader, which comes back as a different port. If it ever fails, hold RST (bottom, by the microSD slot) for 3 s until the LED turns green, then run the script again.
- **Gimbal.** The head is a gimbal backend in `src/stackchan.rs`. Yaw and pitch map directly to pan and tilt: + turns the camera right and up, as measured against a static ceiling. M5Stack's examples call +yaw "left", meaning as seen from in front of the robot. The servos stop 1–2° short of a target, so once the head is still and within 3°, it reports the target. Otherwise face-follow, which waits for the head to arrive, would wait forever.
- **Field of view.** Tilting 10° moved a static ceiling 77.5 of 240 pixels, so the view is 31° tall. The width, 41°, follows from the 4:3 sensor. `calibrate` measures it the same way, on both axes, with the pinhole relation shift = f·tan(angle).

## Protocol

The robot is a serial port (`/dev/cu.usbmodem…` on macOS, `/dev/ttyACM…` on Linux; Espressif's USB vendor ID 0x303a). It sends nothing until it hears `stream`.

| | |
|---|---|
| up | packets: `SCF1`, a type byte, a little-endian u32 length, the payload. `J` is a JPEG frame. `S` is the head state as JSON, every 0.2 s: `yaw`, `pitch`, `moving`, `yawRange`, `pitchRange`, `width`, `height`, `fps`, `camera`, `screen` (its size, `[320, 240]`; version 2), `version`, `reset` (why the robot last restarted, from `esp_reset_reason`; pocket-viewer logs it on connecting), `wdtTask`, `wdtCpu` and `cpu` (the busiest tasks, to tell what tripped a watchdog restart) |
| down | text lines: `stream` (start; re-send at least every 3 s), `move YAW PITCH [SPEED]` (degrees; speed 0…1000), `home`, and from version 2 `show LENGTH` followed by that many bytes of baseline JPEG for the screen (at most 64 KB; send an empty line before it, so a robot that dropped bytes gets back in step), or `show off`. With no picture for 3 s the screen goes back to the status |
