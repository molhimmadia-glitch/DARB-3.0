# DARB 3.0

Source of the Darb launcher TEST v2 build (reconstructed apktool tree, package com.darb.launcher.experimental.v2test).

- Darb_source_116_car3.tar.xz (+ .sha256): current source, versionCode 116, versionName 2.4.24-darb.22-lite1-radioui-fix1-car3. This is recovered smali and resources, not original source. Not runtime tested on a device.
- DARB_3_Phase3_Source.tar.xz: the baseline as supplied (versionCode 112), unchanged.
- patch-baseline112_to_116_car3.diff: all changes from the supplied baseline to the current tree.
- patch-115_to_116_car3.diff: changes from build 115 to 116.
- patch-phase1_113_vs_supplied112.diff, patch/radio_fallback_fix.diff (existing folder): earlier steps.

Rebuild: `java -jar apktool.jar b Darb_source_116_car3`, then zipalign and sign with your own key. No signing key, keys of any kind, APKs or build workflow are stored here.

Known state: not a final release. Night mode, Lite reduction, one-step shortcuts and full screen formatting are unfinished. In-app update points at this repository but no update manifest or release exists yet.
Third-party notices (HERE, OBD data, fonts, open source libraries) are kept in assets/ inside the archive.
