YATHARTH MEDICAL AND CLINIC - ANDROID APP PROJECT

This is an Android Studio project that wraps your uploaded clinic booking website
inside an Android WebView. The HTML file is bundled locally, so the booking UI
can open without hosting the website.

FEATURES
- Preserves the uploaded clinic-booking.html content and its clinic configuration.
- WhatsApp booking link opens through Android's app/browser handler.
- Call, Google Maps directions, and Google Calendar links open externally.
- JavaScript and local storage are enabled for the website.

BUILD THE APK
1. Install Android Studio and its Android SDK (API 35) on a computer.
2. Open this extracted project folder in Android Studio and allow Gradle sync.
3. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Android Studio will show the APK location, usually:
   app/build/outputs/apk/debug/app-debug.apk

To share with patients, use the debug APK for testing. For public Play Store
distribution, create a signed release build and complete Google Play Console
requirements.

PACKAGE
- Application ID: in.yatharthclinic.booking
- App name: Yatharth Clinic
- Minimum Android: Android 6.0 (API 23)

NOTE
This is a WebView-based Android app project, not a precompiled APK. An Android
SDK/Gradle build environment is required to generate the installable .apk file.
