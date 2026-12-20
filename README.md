# Radio Firmware Lab — RadioFoundry RTC fix: MD-UV380 / RT3S family

20 December 2026 | Unofficial community patch | MIT

Fixes loss of satellite UTC after switching off an MD-UV380 / RT3S operating without GPS, including an RTC configuration with an active hardware wake-up timer. Preserves the existing wake-up configuration and compatible clock divider.

## Scope
Based on RadioFoundry commit `31d6bc768311becb9cf84e9fa35aa4fb68a57c2c`. Reported working on four physical radios: two non-GPS MD-UV380 units and two RT3S units, including a GPS-equipped RT3S with GPS disabled. The initial MD-UV380 test verified UTC write/readback and satellite predictions after a 30-second power-off. ARM build and 389 satellite regression checks passed. Other hardware configurations and long-term retention are not established. Do not update an already working radio unnecessarily. RTC backup power must be functional. The patch uses backup register BKP17 as a validity marker; ownership across all variants is not established.

## Download for radio users

**[Download the User Kit](https://github.com/RadioFirmwareLab/RadioFoundry-RTC-Fix/releases/download/v0.1.0-rtc-fix/RFL-RadioFoundry-RTC-Fix-User-Kit.zip)** — the only file you need. Contains the firmware BIN, satellite TLE/UTC updater and instructions. See the [release page](https://github.com/RadioFirmwareLab/RadioFoundry-RTC-Fix/releases/tag/v0.1.0-rtc-fix) for checksums.

## Step-by-step installation

**Before starting:** the RTC fix has been reported working on MD-UV380 and RT3S hardware, including a GPS-equipped RT3S operated with GPS disabled. Use a charged radio, a reliable data cable, and a Windows PC with Chrome or Edge and Python 3 already available for the updater. Save your codeplug and a known-good recovery firmware first. If the RTC fix is already installed, skip step 2.

1. **Download and extract.** Download the User Kit above. Right-click the ZIP, choose Extract All, and open the extracted folder (not the ZIP).
2. **Install the firmware.** Open the [official RadioFoundry flasher](https://radiofoundry.org/flash/). Follow its MD-UV380 / RT3S family instructions to enter update mode. Select the matching MD-UV380 / RT3S hardware target and custom firmware in the flasher. Choose `RadioFoundry-MDUV380-RTC-Fix.bin` from the extracted folder. Retain the existing codec. Do not disconnect until the flasher reports completion. Restart in normal radio mode.
3. **Prepare satellite tracking.** Set your own fixed latitude, longitude and altitude in the radio. Check that the PC clock is correct. Close other radio programming applications.
4. **Open the satellite updater.** In the extracted folder open `Satellite-Updater`, double-click `START-RadioFoundry.cmd` and leave the command window open. If Chrome or Edge does not open automatically, open the localhost URL printed in that window. No separate UTC script is needed.
5. **Load satellites.** Click **Use AMSAT daily TLE bulletin** (internet required) or browse for a current TLE file. Choose up to ten compatible FM satellites. This replaces the radio’s satellite list and frequency profiles.
6. **Send and verify.** Connect the powered-on radio via USB in normal operating mode. Click **Send to radio + set UTC** and select your own radio USB device. Wait for the TLE/profile readback and UTC/RTC result. A command acknowledgement alone is not RTC verification.
7. **Check the radio.** Disconnect USB once complete; look in Tools > Satellite for valid TLE age, UTC and predictions. Switch off and back on to check retention. No transmission is required. Close the updater command window when finished.

If the updater cannot launch, check whether Python 3 is already available. If the radio shows NO UTC or fails verification, stop and read the status; do not repeatedly flash. See `START-HERE.txt` and `Satellite-Updater/READ-ME.txt` for additional details.

## Developer source (optional)

[Download source and tests](https://github.com/RadioFirmwareLab/RadioFoundry-RTC-Fix/releases/download/v0.1.0-rtc-fix/RFL-RadioFoundry-RTC-Fix-Developer-Source.zip). Not needed to install or operate the radio.

Upstream: https://github.com/RadioFoundry/RadioFoundry
On a clean checkout of the pinned commit with its required dependencies and ARM toolchain, run:

```sh
git apply --check radiofoundry-31d6bc76-rtc-fix.patch
git apply radiofoundry-31d6bc76-rtc-fix.patch
make BOARD=mduv380 CONFIG_PERSISTENT_RTC_UTC=y -j2
make BOARD=mduv380 CONFIG_PERSISTENT_RTC_UTC=y stack-check
```

The patch includes host UTC holdover, fixed altitude fallback and persistent RTC changes. Tests are supplied for review; run the scripts with the patched source path (host tests also take the altitude argument). Build timestamps may differ.

Binary SHA-256: `e6e59d466c31f2f984c5099dc0ed69a199dbfe4355b2b66aac87e17c43a5ff1b`

Independent community modification, not an official RadioFoundry release. Upstream MIT license and authors retained. No warranty.

Acknowledgements

Special thanks to Magnus (SA7EMP), Sweden, for independently testing the RTC patch on his GPS-equipped Retevis RT3S and confirming UTC retention and satellite predictions after restart.
