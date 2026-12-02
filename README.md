# GIFT FACEMARK

Complete source project for the GIFT FACEMARK Android app prototype.

## Included
- Student details registration
- Face enrollment: 3–5 face samples, one face per capture
- On-device face descriptor generation and IndexedDB storage
- Live face matching, conservative threshold and ambiguity rejection
- Session attendance and duplicate prevention
- Attendance records and CSV export
- GitHub Actions workflow to build a debug APK

## Build APK
1. Create a new GitHub repository named `GIFT-FACEMARK`.
2. Upload the CONTENTS of this ZIP to the repository root (not the enclosing folder).
3. Open Actions and enable workflows if prompted.
4. Run **Build GIFT FACEMARK APK** or push to `main`.
5. Download artifact `GIFT-FACEMARK-debug-apk` from the successful workflow run.

## ESP32-CAM firmware interface (to be programmed next)
- `GET http://192.168.4.1/status` -> JSON such as `{"camera":"ready"}`
- `GET http://192.168.4.1/capture` -> JPEG still frame
- `POST http://192.168.4.1/display` -> JSON `{ "status":"SUCCESS|NOT_REGISTERED|ALREADY_PRESENT", "name":"...", "roll":"..." }`
- `GET http://192.168.4.1:81/stream` -> MJPEG preview

The app is prepared for this API, but communication will only work after the ESP32-CAM firmware implements it, including CORS/OPTIONS headers. The firmware is deliberately a separate next step.

## Safety and limitations
This is a prototype, not a validated biometric identity system. Thresholds require calibration; false matches and false rejections are possible. Use only with informed permission, keep face templates private on the phone, never commit real face data to GitHub, and provide a non-biometric alternative. Do not use as the sole basis for consequential decisions.
