# Privacy Policy — HeadCamLink

**Last updated:** December 2026  
**Developer:** Artem Danylov ([https://artdanylov.com/](https://artdanylov.com/))

HeadCamLink is a local-network USB camera controller and recording tool for Android and Windows.

## 1. Data Collection & Telemetry
- HeadCamLink does **not** collect, store, or transmit any personal data, analytics, crash telemetry, or advertising identifiers to external servers or third parties.
- There are no user accounts, cloud servers, or tracking SDKs in the application.

## 2. Camera, Microphone & Local Network Permissions
- **Camera & USB Host (`CAMERA`, `USB_HOST`)**: Used exclusively to access the user's connected external USB UVC camera for local preview, local `.mp4` recording, and optional local-network streaming.
- **Microphone (`RECORD_AUDIO`)**: Used exclusively when the user enables audio recording (built-in mic, USB audio, or multi-device audio mix) to embed audio into local `.mp4` recordings.
- **Local Network (`INTERNET`, `ACCESS_WIFI_STATE`, `ACCESS_NETWORK_STATE`)**: Used solely for communication on the user's local Wi-Fi network between the Android app and the user's own PC running HeadCamLink PC (remote start/stop, camera settings, low-latency live preview, and automatic `.mp4` transfer).
- **Foreground Service (`FOREGROUND_SERVICE_*`)**: Keeps active camera recording and `.mp4` transfer running reliably while the screen is off or the app is in the background, with a visible ongoing notification.

## 3. Data Storage & Retention
- Recorded `.mp4` files are stored locally in the app's private storage on the user's device and transferred directly to the folder chosen by the user on their own PC.
- Users can enable automatic deletion of local recordings after confirmed transfer or delete recordings manually at any time.

## 4. Contact
If you have any questions about this Privacy Policy, please contact Artem Danylov via [https://artdanylov.com/](https://artdanylov.com/).
