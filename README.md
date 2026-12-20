# Radio Firmware Lab — RadioFoundry satellite RTC fix

20 December 2026 | Unofficial community patch | MIT

Fixes loss of satellite UTC after switching off a non-GPS MD-UV380, including an RTC configuration with an active hardware wake-up timer. Preserves the existing wake-up configuration and compatible clock divider.

## Scope
Based on RadioFoundry commit `31d6bc768311becb9cf84e9fa35aa4fb68a57c2c`. Physically verified on one non-GPS MD-UV380 (5 W): UTC write/readback and satellite predictions after a 30-second power-off. ARM build and 389 satellite regression checks passed. Other hardware variants, including RT3S with this exact binary, and long-term retention remain unqualified. Do not update an already working radio unnecessarily. RTC backup power must be functional. The patch uses backup register BKP17 as a validity marker; ownership across all variants is not established.

## Install
Back up firmware and codeplug first. Use https://radiofoundry.org/flash/ and select the correct MD-UV380 5 W target, custom firmware image and retain existing codec. Do not use on other targets. Keep a known-good recovery image. Use a compatible TLE/UTC updater to set UTC and observer location/altitude; this package does not include that updater. Confirm RTC write verification and satellite predictions after a power cycle.

## Source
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
