# Android multi-photo test build

This fork can build an ARM64 Android APK with the chat gallery multi-selection fix.

Run the **Android multi-photo preview** workflow from GitHub Actions after the gallery fix is merged. It validates TypeScript/lint and the eight gallery regression tests before generating the Android project and building a release APK.

The artifact contains `open-mobileui-multi-photos-arm64.apk` and `SHA256SUMS`. The APK is signed with the generated Android project's test key, not the publisher's Play Store key. It uses the separate package `com.open.web.ui.multiphoto` and the name **Open MobileUI Multi Photos**, so it installs alongside the official app. It has its own local login/storage. No server URL or account credentials are embedded.

The workflow disables Expo OTA updates and does not use the upstream Expo project or Sentry credentials. The optional feedback-upload backend is unconfigured in this test build. Core chats connect to the Open WebUI server entered at sign-in.

## Phone checks

1. Install the APK and connect to your existing Open WebUI server.
2. In a normal chat, choose **Choose from gallery** and select two or three images in one selection.
3. Check that every selected image has its own attachment preview and finishes uploading before sending.
4. Send one message and check the same chat in the web interface to verify every image was retained.
5. Cancel a later selection and confirm no attachment was added.
6. Check that camera capture and profile-picture selection still select a single image.

These are device checks to perform, not claims that native Android UI behavior has already been validated. Unit tests cover the picker options and chat attachment callbacks.
