# DARB 3.0

Phase 3 source of the Darb launcher (reconstructed apktool tree, package com.darb.launcher.experimental.v2test, versionCode 112).

- DARB_3_Phase3_Source.tar.xz: the source as supplied (baseline, unchanged). sha256 in DARB_3_Phase3_Source.tar.xz.sha256.
- radio_fallback_fix.diff: one fix on top of the baseline (a saved radio package that is invalid now falls back to auto-detect). Apply to smali_classes2/com/mycarlauncher/pro/Radio.smali in the extracted tree.
- No build workflow, keys or APKs are stored here.
