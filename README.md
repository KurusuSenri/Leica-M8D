# M8D

**English** · [简体中文](README.zh-CN.md)

**Adjust ISO, dial in exposure compensation, and switch user profiles without looking at the rear screen.**

<p align="center">
  <img src="docs/images/shoulder-display.png" width="47%" alt="Top LCD showing ISO, exposure compensation, user profile and remaining frames">
  <img src="docs/images/shoulder-menu.png" width="48%" alt="Alpha 4 menu showing Remaining and Enhanced above EXIF Mask (emulator)">
</p>

Leica M8 firmware modification · Alpha 4 · Based on Leica firmware 2.014 · Tested on one M8

[Features](#features) · [Controls](#controls) · [Download & Installation](#download--installation) · [Known Issues](#known-issues) · [Research and Documentation](#research-and-documentation) · [Credits & License](#credits--license)

## About M8D

M8D puts your shooting settings on the Leica M8’s top LCD. In Enhanced mode, press DELETE to switch between ISO and exposure compensation, then turn the rear dial to adjust the value. Hold PROTECT and turn the dial to switch user profiles.

The M8’s standard DNG mode uses 8-bit nonlinear encoding. Leica firmware 2.014 also has a hidden mode that captures the full 14-bit RAW data. M8D brings **JPG fine+RAW** into the regular SET menu and writes the 14-bit data directly to a DNG file in the camera. The original DNG and DNG+JPG modes remain available.

This repository contains the reverse engineering notes. Look for firmware downloads under **Releases**.

## Features

### Top LCD and camera information

- **Shoulder Display** — Choose **Remaining** for the original frame counter or **Enhanced** to access ISO, exposure compensation, and user profiles from the top LCD.
- **User Profile** — Check the active profile on the top LCD and switch profiles with the rear dial. A dash indicates that you’ve changed settings manually.
- **Camera stats** — Press INFO to see the shutter count, battery level, camera temperature, lens code, and firmware identifier (`2.014 / M8D`).

### 14-bit DNG and playback

- **In-camera DNG** — Select `SET → Compression → JPG fine+RAW`. Each shot produces a Fine JPEG and a 14-bit DNG with the same base filename. The camera remembers this setting after power-off.
- **Per-shot metadata** — The DNG stores 14-bit samples in a 16-bit container, along with the camera’s white balance, exposure data, Leica MakerNote, color matrices, and an ISO-dependent black level.
- **Preview and playback** — Auto Review displays the shot after capture. The camera uses the companion JPEG for playback and zoom. On macOS, Finder uses the 160 × 120 JPEG embedded in the DNG for its thumbnail.

### EXIF Mask

Some high-ISO 14-bit DNGs show a pronounced purple cast in applications such as Photomator. Tests on copies of the same photo showed that changing the DNG’s `UniqueCameraModel` tag alone can affect color rendering. The exact cause is still unclear.

EXIF Mask changes this tag only in new 14-bit DNGs. The setting works independently of Shoulder Display and persists after power-off.

| Setting | UniqueCameraModel | When to use it |
| --- | --- | --- |
| Off (default) | `M8 Digital Camera` | Keep the original camera identification and Lightroom’s Adobe Color profile. |
| On | `M8 Digital Camera 14bit` | Try this if you see a purple cast at high ISO. Compare shots of the same scene. |

EXIF Mask leaves the RAW samples, black level, white level, and standard `Model` tag unchanged. It does not remove the camera serial number.

## Controls

Select `MENU → Shoulder Display → Enhanced`, then return to shooting mode.

| Action | Result |
| --- | --- |
| Press DELETE | Switch between ISO and exposure compensation (EV). |
| Turn the rear dial | Adjust the value shown on the top LCD. |
| Hold PROTECT | Show the active user profile. |
| Hold PROTECT and turn the rear dial | Cycle in either direction through the factory defaults and three saved profiles. Each click applies the selection immediately. |
| Hold the Up button | Show the remaining frame count until you release the button. |

**Reading the top LCD** — In EV mode, `-03` means −1/3 EV and `-10` means −1 EV. In profile mode, `0` means factory defaults, `1` through `3` are saved profiles, and a dash means you’ve changed settings manually.

**Switching profiles replaces unsaved adjustments.** Your three saved profiles stay intact.

In shooting mode, press INFO to open Camera stats. Press INFO or SET to close it. This works in both Shoulder Display modes.

## Download & Installation

**Compatibility** — Alpha 4 is based on Leica M8 firmware 2.014 and has been tested on one M8. Other camera models and starting firmware versions are unverified. An interrupted update can leave the camera unable to start. Read [Known Issues](#known-issues) before installing.

### 1. Download and verify

Open **Releases → Alpha 4 → Assets** in this repository and download the `.upd` file. GitHub’s automatic source archives contain only the repository files.

| Alpha 4 | Expected value |
| --- | --- |
| File size | 5,017,486 bytes |
| SHA-256 | `e683d14b3c01ad13e5065f054fc0a245afd15f7cb1710c3b32333df3c4cf42ea` |

Run the appropriate command in your download folder, substituting the actual filename if needed. **Do not install the file if the checksum differs.**

macOS

```sh
shasum -a 256 M8-2_014-shoulder-alpha-4.upd
```

Windows PowerShell

```powershell
Get-FileHash .\M8-2_014-shoulder-alpha-4.upd -Algorithm SHA256
```

### 2. Prepare the SD card and update the camera

1. Fully charge the battery, back up the photos on your card, and note your camera settings. The update may reset them to their defaults.
2. Format the backed-up SD card in the camera. Turn the camera off, remove the card, and connect it to your computer using a card reader.
3. Copy the verified firmware to the root of the card. Rename the copy **`M8-2_014.UPD`**. Check for a duplicate file extension and make sure there are no other firmware files on the card.
4. Eject the card safely, insert it into the camera, and close the baseplate. Turn the camera on, wait at least three seconds, and confirm the update when prompted.
5. **Leave the camera on with the battery and card in place throughout the update.** When the camera prompts you to restart, switch it off and back on.

Leica’s [M8 firmware update instructions (PDF)](https://leica-camera.com/sites/default/files/Instruction%20Firmware%20Update%20M8_M9_MM_ME_en.pdf#page=1) describe the original update procedure.

### 3. First use

1. In shooting mode, press INFO and check that Firmware reads `2.014 / M8D`. This identifies the M8D series. Use the download’s SHA-256 to identify the exact build.
2. Select `SET → Compression → JPG fine+RAW`. Take a shot and check that the card contains matching `.JPG` and `.DNG` files. Press PLAY and try zooming in.
3. Select `MENU → Shoulder Display → Enhanced`. Press DELETE to switch between ISO and EV.
4. Leave EXIF Mask off if you’re unsure whether you need it.

## Known Issues

- **Storage and playback** — Each 14-bit DNG takes about 21 MB, plus the companion JPEG. If you delete the JPEG from the card, the camera may skip that shot during playback. The browser identifies M8D DNGs by file size, so it may also skip an unrelated DNG of exactly the same size.
- **High-ISO color** — EXIF Mask may reduce a purple cast in some applications, but Lightroom may stop offering Adobe Color. Results vary by application and version.
- **Top LCD symbols** — Negative EV values and the profile dash use reserved display codes. If the actual remaining frame count matches one of those codes, the LCD may show the corresponding symbol.
- **Rollback** — Alpha 4 modifies both the PXA and M16C firmware. See the R1 rollback test below. Before reverting to an older M8D build, turn off EXIF Mask so that the older build can read your Shoulder Display preference.

### M16C rollback test

One M8 running Alpha 4 was tested with R1, a diagnostic build of Leica 2.014. R1 keeps the stock M16C firmware and changes only the frame count the PXA sends to the top LCD. During this test, the numbers serve as diagnostic signals.

1. Use a 16 GB SD card with at least 12 GB free. Set ISO 160, select DNG and exit SET. Check that the top LCD shows `106` to confirm the diagnostic code is running.
2. Select JPG basic at 1 MP and exit SET. R1 sends `60010`. The stock M16C displays `999`, while the Alpha 4 display code shows `-10`.
3. To double-check, switch back to DNG and look for `106` again. Without the control reading, `999` alone is inconclusive.

**Observed on camera** — The top LCD showed `106` in DNG and `999` in JPG, consistent with stock M16C display behavior. This test used R1. It did not test the unmodified Leica package directly or verify the M16C flash byte by byte.

## Research and Documentation

The following research notes are in **Simplified Chinese**. They document the original firmware, the changes in Alpha 4, and the evidence behind each finding. Unless otherwise specified, addresses are PXA virtual addresses for firmware 2.014. File offsets are zero-based and measured in bytes.

| Research note | What it covers |
| --- | --- |
| [01 · RAW mode and settings](docs/research/01-raw-mode.md) | How the camera retains JPG fine+RAW after a restart |
| [02 · DNG writing and metadata](docs/research/02-dng.md) | The 14-bit image data, white balance, and black level |
| [03 · JPEG pairing and playback](docs/research/03-playback.md) | The different image sources used for PLAY, Auto Review, and desktop thumbnails |
| [04 · Embedded JPEG](docs/research/04-jpeg.md) | How the thumbnail fits in the last row and how V2 corrects color |
| [05 · Top LCD, controls, and body communication](docs/research/05-shoulder.md) | Negative EV, profile switching, and the remaining frame count |
| [06 · Menus, settings, and localization](docs/research/06-menu.md) | How both options persist and follow the camera’s language setting |
| [07 · Camera identification and stats](docs/research/07-camera.md) | The tag changed by EXIF Mask and the source of the INFO readings |
| [08 · Build and verification records](docs/research/08-evidence.md) | Build identification, hardware tests, image samples, and emulation |
| [09 · M16C rollback](docs/research/09-m16c-restore.md) | R1 test results on one M8 and the limits of the top LCD check |

## Credits & License

M8D’s original work is available under the [MIT License](LICENSE). Leica firmware and other third-party materials retain their respective licenses.

- [gasdevmco / leica-m8-firmware](https://github.com/gasdevmco/leica-m8-firmware) — The foundation of M8D. This project introduced persistent RAW selection, in-camera 14-bit DNG, camera statistics, and rear-dial adjustments. Its [MIT License](https://github.com/gasdevmco/leica-m8-firmware/blob/main/LICENSE) covers the upstream project’s original work.
- [WarsawYing / m8-firmware-refresh](https://github.com/WarsawYing/m8-firmware-refresh) — Its [approach to allocating firmware space](https://github.com/WarsawYing/m8-firmware-refresh/blob/4efb734dc23612ac34f45e21a18a05f9116fbe89/firmware_patch/build_quick.py) inspired M8D’s reuse of several PXA debug command regions for the JPEG encoder and EXIF menu.
