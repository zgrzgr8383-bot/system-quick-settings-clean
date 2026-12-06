# system-quick-settings-clean

Private backup of the cleaned build of 系统快速设置 v1.1.2
(package `com.panruyiapp.quick.settings.cn`, versionCode 112).

## File

- `system-quick-settings-clean-vip.apk` — 5,603,161 bytes, about 5.4 MB
- SHA256: `f3f4209d694631a4532cf2bee6566821baa9edd8b16fffa149e08a01cac6aca3`
- `REMOVAL-LIST.md` — full removal list, leftovers, and install notes.

## What was removed

1. WeChat Pay entry (WXPayEntryActivity, OpenSDK 186 classes, AppId).
2. Umeng analytics (617 classes, libumeng-spy.so on 3 architectures, init calls, AppKey, AD_ID permission).
3. Gromore ads — the original package contained no Gromore SDK; only 4 dead constants were cleared.
4. VIP fullscreen popup — `canBeUse()` / `isVip()` forced true, purchase dialogs made no-ops, dialog text neutralised.

## Verification

lint-gate (`lint-gate.sh`, official Android build-tools, zipalign first, then apksigner): 9/9 PASS.
v2 and v3 signing true, zipalign 4-byte alignment PASS, aapt2 parses the package.
Forbidden strings (WeChat Pay / Umeng / Gromore / VIP popup) — 0 hits in the final package.

## Install

- Uninstall the original app first. The signature changed to a local self-signed key, so it cannot install over the original.
- Future updates must use the same signing key.
- Not tested on a real device. Install on a spare phone or work profile first and tap through each feature.

Private repo — personal backup only, not for distribution.
