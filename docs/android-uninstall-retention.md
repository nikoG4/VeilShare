# Android uninstall retention (phase 1)

Android 10+ system uninstall UI can offer a choice to retain the app's private user data. VeilShare opts in with `android:hasFragileUserData="true"`. This does not enable Android cloud backup; `allowBackup=false` and existing backup exclusion rules remain unchanged. No vault files, keys, paths or encryption formats change.

## User flow

- In the Android Settings/app launcher uninstall dialog, select the keep-data checkbox to retain private data, or leave it unchecked to delete it.
- Not all uninstall surfaces or OEM builds expose the checkbox (notably Play Store may not).
- Retention is app-wide, not per vault. It applies to same-package, compatible-signer reinstalls only. It is not a portable backup, and cannot recover previously deleted data.
- Never uninstall a working install for a signature mismatch unless a verified portable backup exists. Keeping private data may also retain the package signing record and prevent a different signer from installing.
- Android 9 and older do not support this opt-in.

## Manual release gate (Android API 29 and 35+, Samsung device if available)

Use disposable test photos only. Build two APKs signed with the same key and a third APK signed with a different key. Install the updated manifest before testing.

1. Configure both spaces with distinct codes, import one file in each, record SHA-256 after opening.
2. Update with matching signer; confirm both files and codes survive.
3. Uninstall via system Settings, select keep data, reinstall same signer; confirm both files and hashes.
4. Repeat with keep data unchecked; confirm first-run setup and no old vault data.
5. Repeat with a different signer; document OS rejection or behavior; do not clear data as a workaround.
6. Check that no Android backup or exported plaintext is introduced.
7. Check launcher/Settings/Play uninstall surfaces separately.

## Follow-up P0: portable persistence policy

Native retention is not a replacement for a verified encrypted portable backup. Add per-space opt-in persistence via Storage Access Framework, explicit recovery credential with a strong KDF, authenticated versioned container, no plaintext or reliance on Android Keystore alone, transactional verified migration, and explicit restore on fresh installation. Keep both spaces isolated, avoid metadata that identifies REAL/DECOY, and ensure no silent fallback or destructive migration if SAF permission is revoked or a write fails. Turning persistence off must explain any previously exported copies may remain, and must verify deletion of managed copies before claiming the mode changed. Test crash/recovery, wrong password, corruption, cancellation, insufficient storage, signature mismatch, different device, and PIN rotation. Do not publish as a complete feature until these gates pass.
