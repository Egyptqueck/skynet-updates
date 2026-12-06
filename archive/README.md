# Rollback copies

Each folder keeps the APK and manifest that were live at that version.
To put one back: copy its skynet-latest.apk over ../../skynet-latest.apk and its manifest.json over ../../manifest.json, then commit and push.
The app updater only moves forward (it compares versionCode), so a rollback needs a manual install of the old APK, not the in-app update.
