Increase the versionCode with the following steps:

1. Increase the versionCode so that the new version can uploaded to the Google Play Store and click pub get and restart your app or run "flutter run" in the android studio Terminal.

Manual on Stackoverflow: https://stackoverflow.com/questions/53570575/flutter-upgrade-the-version-code-for-play-store

For building a signed *.aab file for the Google Play Console following this steps:

2. Open the android folder from the project in android studio.
3. Select Build => Generate Signed Bundle / APK... => Android App Bundle
4. Make the following settings and click Next:

![grafik](https://user-images.githubusercontent.com/93829086/213862806-3d828580-e278-4be0-962d-9facab7b5a4f.png)

5. Choose the build variants you want e.g. release and click Finish.
6. The generated app-release.aab file is under the project folder: ../android/app/release/app-release.aab

Manual in a Stackoverflow article: https://stackoverflow.com/questions/59647386/how-to-build-a-signed-bundle-aab