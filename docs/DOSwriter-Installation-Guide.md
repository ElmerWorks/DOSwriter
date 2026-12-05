# Installing DOSwriter on Android

DOSwriter is distributed as an APK (Android application package). Installation requires sideloading because the application is distributed outside the Google Play Store.

## 1. Download the APK

1. Open the DOSwriter GitHub repository.
2. Navigate to **Releases**.
3. Download the latest DOSwriter APK to your Android device.

**Download:** [DOSwriter APK – GitHub Releases](https://github.com/ElmerWorks/DOSwriter/releases)

Alternatively, download the APK to a PC and transfer it to your Android device using a USB cable.

## 2. Allow installation from unknown sources

Android restricts installation of applications obtained outside the Google Play Store.

1. Open Android **Settings**.
2. Search for **Install unknown apps**.
3. Select the application used to download or open the APK (typically Chrome or Files).
4. Enable **Allow from this source**.

The exact menu location varies by Android version and device manufacturer.

## 3. Install DOSwriter

1. Open the Android **Files** application or another file manager.
2. Navigate to the Downloads folder (or wherever you copied the APK).
3. Tap the DOSwriter APK file.
4. Review the installation prompt.
5. Tap **Install**.
6. When installation finishes, select **Open** or locate DOSwriter in the application launcher.

## 4. Security warnings and possible installation problems

Android or Google Play Protect may display security warnings when installing applications outside the Play Store.

- **Unknown app warning:** This is normal for applications distributed outside Google Play. Verify that the APK came from the official DOSwriter GitHub repository.
- **Play Protect scan:** Android may offer to scan the APK before installation. Allow the scan and review its result.
- **Installation blocked:** Verify that Allow from this source is enabled for the browser or file manager opening the APK.
- **App not installed:** Check that sufficient storage is available and that the APK is compatible with your Android version.
- **Existing installation:** If an older version has a different signing key, Android may refuse to install the new version over it. Uninstalling the older version may be necessary. Back up any important files first.

**Security recommendation:** After installation, return to Install unknown apps and disable Allow from this source. DOSwriter will continue to work normally.

There is no need to disable Google Play Protect globally.

## 5. Additional documentation

- [Android Developers – Distributing Your App Outside Google Play](https://developer.android.com/studio/publish)
- [Google Android Help – Download Apps from Other Sources](https://support.google.com/android/answer/9457058)
- [Google Play Protect – App Security and Scanning](https://support.google.com/android/answer/2812853)