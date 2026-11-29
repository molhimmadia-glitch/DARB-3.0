# DARB 3.0

Phase 3 source of the Darb launcher (reconstructed apktool tree, package com.darb.launcher.experimental.v2test, versionCode 112).

- DARB_3_Phase3_Source.tar.xz: the source as supplied (baseline, unchanged).
- patch/radio_fallback_fix.diff and patch/Radio.smali: one fix on top of the baseline (a saved radio package that is invalid now falls back to auto-detect). Apply the diff to smali_classes2/com/mycarlauncher/pro/Radio.smali in the extracted tree.
- No build workflow is included. No keys or APKs are stored here.
