# Emta for Android

This repo turns the Emta web app (from the ZalabyaDev/Waqt repo) into an Android app.
GitHub builds it in the cloud: Actions tab -> "Build Emta" -> Run workflow.
When it finishes, download "emta-apk" from the run page and install it on your phone.

- App ID: com.zalabyadev.emta (never change this once the app is on Google Play)
- To update the app: update index.html in the Waqt repo, then run the workflow again.
- debug.keystore is only for test builds. Google Play uses a separate key.

## Google Play

- Each run also makes "emta-play-bundle", a zip with the signed app-release.aab to upload in Play Console.
- It needs two repository secrets (Settings -> Secrets and variables -> Actions):
  UPLOAD_KEYSTORE_BASE64 (the upload key file, PKCS12, key alias "upload", as base64) and UPLOAD_KEYSTORE_PASSWORD.
  Never put the key or its password in this repo: it is public.
- Without the secrets the run still works, but only gives you the test APK.
