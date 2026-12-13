# The Saviour

An Android personal safety and anti-theft application built with Kotlin and Jetpack Compose (Material 3).

Built as a personal hobby project to explore Android Accessibility Services, background location tracking, foreground services, and emergency SMS automation in a clean Material You interface.

![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B-3DDC84?style=flat-square)
![Language](https://img.shields.io/badge/Language-Kotlin-7F52FF?style=flat-square)
![UI](https://img.shields.io/badge/UI-Jetpack%20Compose%20M3-4285F4?style=flat-square)
![SDK](https://img.shields.io/badge/Target%20SDK-35-blue?style=flat-square)

---

## Overview

In an emergency or theft scenario, unlocking a phone to call for help or prevent someone from powering it off is often impossible. The Saviour runs quietly in the background to provide instant hardware-button SOS alerts and a realistic fake shutdown screen that keeps the phone traceable.

## Key Features

- **Triple Power Button SOS (`SaviourForegroundService`)**: Pressing the power button 3 times within 2.4 seconds triggers an emergency alert. The app enables GPS/mobile data (where permitted), retrieves the live coordinates using `FusedLocationProviderClient` with a 10-second timeout fallback to `LocationManager`, and sends an SMS containing a Google Maps link and current battery level to all saved emergency contacts.
- **Fake Switch-Off Protection (`SaviourAccessibilityService` + `FakeShutdownActivity`)**: Intercepts the system power-off menu, dismisses the real shutdown dialog, plays a realistic "Shutting down..." animation with vibration, and locks the display into a pitch-black screen while secretly dispatching location SOS alerts in the background.
- **Secret Owner Unlock**: Rapidly tap the **top-left corner 5 times** to exit the fake shutdown screen and return to normal use.
- **Emergency Contacts Manager (`SaviourRepository`)**: Add, validate, view, and manage trusted emergency contacts directly from the Material 3 dashboard with live SOS status updates.
- **Boot Persistence (`BootCompletedReceiver`)**: Automatically restarts background protection after the device reboots.

## Tech Stack

- **Language**: Kotlin (JVM 17)
- **UI**: Jetpack Compose with Material 3 (`androidx.compose:compose-bom:2024.10.01`)
- **Concurrency**: Kotlin Coroutines (`kotlinx-coroutines-android`)
- **Location & Messaging**: Google Play Services Location (`21.3.0`), Android `LocationManager`, Android `SmsManager`
- **System Integration**: Foreground Services (`specialUse` + `location`), Accessibility Service, Broadcast Receivers
- **SDK Support**: `minSdk 26` (Android 8.0) to `targetSdk 35` (Android 15)

## Project Structure

```text
The-Saviour-App/
├── .github/workflows/build.yml                 # Automated Gradle CI & Release build
├── dist-apk/The-Saviour-debug.apk              # Prebuilt debug APK
└── app/src/main/java/com/roshan/thesaviour/
    ├── MainActivity.kt                         # Material 3 dashboard & permission setup
    ├── data/
    │   └── SaviourRepository.kt                # Emergency contacts & settings storage
    ├── receiver/
    │   └── BootCompletedReceiver.kt            # Auto-start protection on device boot
    ├── service/
    │   ├── SaviourForegroundService.kt         # Triple power-button listener & SOS runner
    │   └── SaviourAccessibilityService.kt      # Power-menu interception & quick-tile helper
    ├── ui/
    │   ├── FakeShutdownActivity.kt             # Realistic fake power-off overlay & secret unlock
    │   └── theme/Theme.kt                      # Material You color & typography theme
    └── util/
        ├── SosLocationAndSmsManager.kt         # Live GPS lookup, battery status, & SMS dispatch
        └── SystemToggleHelper.kt               # Mobile data & GPS toggle utilities
```

## Setup & Installation

### Option 1: Install Prebuilt APK (Recommended)
1. Download the latest `The-Saviour.apk` (v1.1.0) from [GitHub Releases](https://github.com/Roshan-Ingle/The-Saviour-App/releases/latest).
2. Install it on an Android 8.0+ device.
3. Open the app, add at least one emergency contact, and grant Location, SMS, Notification, Overlay, and Accessibility permissions.

### Option 2: Build from Source
```bash
git clone https://github.com/Roshan-Ingle/The-Saviour-App.git
cd The-Saviour-App
./gradlew assembleRelease
```
You can also trigger the **Build The Saviour APK** workflow in the GitHub **Actions** tab and download the compiled APK from the workflow artifacts.

### Optional: Silent GPS / Data Toggle via ADB
To allow the app to toggle location settings silently without tapping Quick Settings tiles, grant `WRITE_SECURE_SETTINGS` once via ADB:

```bash
adb shell pm grant com.roshan.thesaviour android.permission.WRITE_SECURE_SETTINGS
```

## Author

Built as a personal hobby project by **Roshan Ingle** ([GitHub](https://github.com/Roshan-Ingle)).
