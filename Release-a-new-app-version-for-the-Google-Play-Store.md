1. Increase the versionCode so that the new version can upload to the Google Play Store and click pub get.
Manual on Stackoverflow: https://stackoverflow.com/questions/53570575/flutter-upgrade-the-version-code-for-play-store
2. Restart Android Studio with the project.

For building a signed *.aab file for the Google Play Console following this steps:

3. Open the android folder from the project in android studio.
4. Select Build => Generate Signed Bundle / APK... => Android App Bundle
5. Make the following settings and click Next:

![grafik](https://user-images.githubusercontent.com/93829086/213862806-3d828580-e278-4be0-962d-9facab7b5a4f.png)

6. Choose the build variants you want e.g. release and click Finish.
7. The generated app-release.aab file is under the project folder: ../android/app/release/app-release.aab

Manual in a Stackoverflow article: https://stackoverflow.com/questions/59647386/how-to-build-a-signed-bundle-aab