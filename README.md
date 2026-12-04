# Power Sound downloads

Official downloadable builds of Power Sound. This repository contains release artifacts and checksums; application source is maintained separately.

## Android 1.0.2 — initial website release

Android 8.0 or later. The APK is signed for direct distribution; it is not a Google Play release. Signature and SHA-256 were checked. Physical-device installation and upgrade testing remain outstanding. Earlier debug builds use a different key and cannot be directly upgraded to this APK. Back up existing app data before considering removal of an earlier build.

[Android downloads](https://github.com/cloud1478-dev/powersound-downloads/releases/tag/android-v1.0.2)

## Windows 0.2.0 Preview

Windows 11 x64, available as an installer or portable executable. Both are unsigned preview builds. Windows may display Unknown publisher or block them through SmartScreen/Smart App Control. Do not disable Windows protection or add exclusions. If blocked, wait for a signed or Store release. Installation/uninstallation wizard and interactive portable-launch checks are not complete.

Portable stores its music and preferences in `Power Sound Data` beside the executable. Place it in a writable folder. Close the app before moving the executable and that data folder together.

[Windows downloads](https://github.com/cloud1478-dev/powersound-downloads/releases/tag/windows-v0.2.0-preview.1)

## Verify files

Each release provides `SHA256SUMS.txt`. On Windows use `Get-FileHash -Algorithm SHA256 <downloaded-file>` and compare the full hash. A matching hash verifies that the file matches the published artifact; it does not establish Windows publisher trust or certify compatibility.

Official website: https://power-sound.cloud1478.workers.dev/

## Feedback

Sign in to GitHub to [report a bug](https://github.com/cloud1478-dev/powersound-downloads/issues/new?template=bug-report.yml) or [request a feature](https://github.com/cloud1478-dev/powersound-downloads/issues/new?template=feature-request.yml). Forms cover Android, Windows Installer and Windows Portable. Issue text and attachments are public; please leave out private music and personal information.
