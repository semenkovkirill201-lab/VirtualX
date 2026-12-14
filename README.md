# VirtualX Gaming Overlay

**VirtualX** is an Android overlay that brings PC‑style gamepad controls, gyroscope aiming, and haptic feedback to cloud‑gaming services such as GeForce NOW.

## Features

- Floating control pill with auto‑centering across orientations.
- Full gamepad layout (analog sticks, d‑pad, buttons, triggers).
- Gyroscope‑based mouse look (right stick emulation).
- Haptic feedback on button presses.
- Persistent profile management (multiple control profiles).
- Jetpack Compose UI with smooth animations.

## Screenshots

| Home | In-Game |
| :---: | :---: |
| ![Home](screens/Home.jpeg) | ![In-Game](screens/InGame.jpeg) |

| Settings | Keyboard/gamepad |
| :---: | :---: |
| ![Settings](screens/Settings.jpeg) | ![Edit Controls](screens/Keys.jpeg) |

| Edit Controls | Profiles |
| :---: | :---: |
| ![Settings](screens/EditControls.jpeg) | ![Profiles](screens/Profiles.jpeg) |

Disclaimer: Games shown in screenshots are for demonstration purposes only and belong to their respective owners.

## Getting Started

1. **Prerequisites**
   - Android Studio with JDK 21 and Android SDK Platform 35.
   - Android device with API 26+.
   - Shizuku installed and granted root/privileged access (required for input injection).

2. **Build the app**
   ```bash
   cd "/VirtualX"
   ./gradlew assembleDebug
   ```
   The APK will be generated in `app/build/outputs/apk/debug`.

3. **Install & run**
   - Transfer the APK to your device and install.
   - Open the app, enable the overlay permission, and toggle the floating pill.
   - Use the Settings screen to enable gyroscope aiming and adjust sensitivity.

## Permissions and privacy

- The overlay permission displays the floating gamepad controls over other apps.
- The Accessibility Service dispatches gestures for configured controls and can optionally filter volume keys for macros. It does not retrieve window content or monitor accessibility events.
- Shizuku is used, only after the user grants its permission, to access Android's input service for virtual gamepad and touch input.
- The app does not request internet access and does not download executable files.
- Foreground service and notification permissions support the persistent gamepad overlay while it is active.

Play Protect may scrutinize sideloaded apps that use accessibility, overlay, or privileged input APIs. These permissions support VirtualX's advertised controls; do not disable Play Protect to install the app. Review the source and only install builds from a source you trust.

`assembleDebug` creates a debuggable APK signed with the local debug key for testing. Do not distribute that APK as a production release. Production builds should be signed with the developer's private release key and distributed with clear permission disclosures.

## Contribution

Feel free to open issues or submit pull requests. Please follow these steps:

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Make your changes, ensuring the code builds.
4. Run `./gradlew lint` and address any warnings.
5. Commit with clear messages and push.
6. Open a PR targeting `master`.

## License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.
