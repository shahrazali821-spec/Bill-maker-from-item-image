
Mini POS — Ready-to-build web project
====================================

What's included:
- Vite + React web app in `src/`
- Export button and localStorage persistence
- Ready to build to Android using Capacitor or be used with Expo

How to build APK (using Capacitor) on your computer:

1) Prerequisites (install once)
   - Node.js (16+), npm or yarn
   - Java JDK 11+
   - Android Studio (for SDK, emulator, and build tools)
   - npm install -g @capacitor/cli

2) Steps
   ```bash
   # install deps
   npm install

   # build web assets
   npm run build

   # install capacitor and initialize (only first time)
   npm install @capacitor/core @capacitor/cli --save
   npx cap init mini-pos com.example.minipos

   # copy web build to native project
   npx cap add android

   # copy web files to native
   npx cap copy

   # open Android Studio to build an APK
   npx cap open android
   ```
   In Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s)

3) Alternative: Use Expo/EAS (managed workflow) to build without local Android Studio.
   - Requires an Expo account and EAS paid plan for some features.
   - See Expo docs: https://expo.dev

If you want, I can also:
- Add Capacitor setup files (scripts) inside this project.
- Give a step-by-step while you run commands and help fix errors.
