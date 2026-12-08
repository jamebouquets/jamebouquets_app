Offfial Apk of Jame Bouquets

## Signed updates
The APK is built in the source repository, jamebouquets/jame_bouquets. The public download page follows the latest stable release in this repository.

Before running the **Build signed Android release candidate** workflow, configure a protected GitHub Actions environment named android-release. Set the original v1.2 signing keystore (base64) and passwords as environment secrets: ANDROID_KEYSTORE_BASE64, ANDROID_KEYSTORE_PASSWORD, ANDROID_KEY_ALIAS and ANDROID_KEY_PASSWORD. Never commit or share these values. The workflow verifies the certificate of the original public APK and refuses a differently signed build. Select a reviewed source commit on main and its exact version. Test the signed artifact on a device with the existing public APK installed before creating a stable release. Upload JameBouquets.apk to a new release tagged v1.3 (or the actual version). The download page and native updater detect it automatically. No APK is automatically published by the build workflow. Increase Android versionCode for every release.
