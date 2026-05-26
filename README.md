This is a new [**React Native**](https://reactnative.dev) project, bootstrapped using [`@react-native-community/cli`](https://github.com/react-native-community/cli).

# Getting Started

> **Note**: Make sure you have completed the [Set Up Your Environment](https://reactnative.dev/docs/set-up-your-environment) guide before proceeding.

## Step 1: Start Metro

First, you will need to run **Metro**, the JavaScript build tool for React Native.

To start the Metro dev server, run the following command from the root of your React Native project:

```sh
# Using npm
npm start
npm start -- --reset-cache
# OR using Yarn
yarn start
```

## Step 2: Build and run your app

With Metro running, open a new terminal window/pane from the root of your React Native project, and use one of the following commands to build and run your Android or iOS app:

### Android

```sh
# Using npm
npm run android

# OR using Yarn
yarn android
```

### iOS

For iOS, remember to install CocoaPods dependencies (this only needs to be run on first clone or after updating native deps).

The first time you create a new project, run the Ruby bundler to install CocoaPods itself:

```sh
bundle install
```

Then, and every time you update your native dependencies, run:

```sh
bundle exec pod install
```

For more information, please visit [CocoaPods Getting Started guide](https://guides.cocoapods.org/using/getting-started.html).

```sh
# Using npm
npm run ios

# OR using Yarn
yarn ios
```

If everything is set up correctly, you should see your new app running in the Android Emulator, iOS Simulator, or your connected device.

This is one way to run your app — you can also build it directly from Android Studio or Xcode.

## Step 3: Modify your app

Now that you have successfully run the app, let's make changes!

Open `App.tsx` in your text editor of choice and make some changes. When you save, your app will automatically update and reflect these changes — this is powered by [Fast Refresh](https://reactnative.dev/docs/fast-refresh).

When you want to forcefully reload, for example to reset the state of your app, you can perform a full reload:

- **Android**: Press the <kbd>R</kbd> key twice or select **"Reload"** from the **Dev Menu**, accessed via <kbd>Ctrl</kbd> + <kbd>M</kbd> (Windows/Linux) or <kbd>Cmd ⌘</kbd> + <kbd>M</kbd> (macOS).
- **iOS**: Press <kbd>R</kbd> in iOS Simulator.

## Congratulations! :tada:

You've successfully run and modified your React Native App. :partying_face:

### Now what?

- If you want to add this new React Native code to an existing application, check out the [Integration guide](https://reactnative.dev/docs/integration-with-existing-apps).
- If you're curious to learn more about React Native, check out the [docs](https://reactnative.dev/docs/getting-started).

# Troubleshooting

If you're having issues getting the above steps to work, see the [Troubleshooting](https://reactnative.dev/docs/troubleshooting) page.

# Learn More

To learn more about React Native, take a look at the following resources:

- [React Native Website](https://reactnative.dev) - learn more about React Native.
- [Getting Started](https://reactnative.dev/docs/environment-setup) - an **overview** of React Native and how setup your environment.
- [Learn the Basics](https://reactnative.dev/docs/getting-started) - a **guided tour** of the React Native **basics**.
- [Blog](https://reactnative.dev/blog) - read the latest official React Native **Blog** posts.
- [`@facebook/react-native`](https://github.com/facebook/react-native) - the Open Source; GitHub **repository** for React Native.


# Toolonex React Native WebView App

React Native Android application for loading the Toolonex website inside a native mobile app using WebView.

---

# Features

- React Native 0.76+
- TypeScript support
- WebView integration
- Loading animation
- Environment variable support using `.env`
- Custom app icon
- Android APK build support

---

# Requirements

## Install Required Software

### Node.js

Recommended:

- Node.js 20 LTS

Check version:

```bash
node -v
npm -v
```

---

### Java JDK

Install JDK 17:

```bash
sudo apt install openjdk-17-jdk
```

Check:

```bash
java -version
```

---

### Android Studio

Install Android Studio with:

- Android SDK
- Platform Tools
- Emulator
- Build Tools

---

# Create React Native App

```bash
npx @react-native-community/cli init ap
```

Open project:

```bash
cd ap
```

---

# Install Dependencies

## WebView

```bash
npm install react-native-webview
```

## Environment Config

```bash
npm install react-native-config
```

---

# Environment Setup

Create `.env` file in project root:

```env
WEB_URL=https://www.toolonex.com
```

---

# Configure Android Environment Variables

Open:

```text
android/app/build.gradle
```

Add at top:

```gradle
apply from: project(':react-native-config').projectDir.getPath() + "/dotenv.gradle"
```

---

# App.tsx Setup

Replace `App.tsx` with:

```tsx
import React, { useState } from 'react';
import {
  SafeAreaView,
  StatusBar,
  View,
  Text,
  ActivityIndicator,
  StyleSheet,
} from 'react-native';

import { WebView } from 'react-native-webview';
import Config from 'react-native-config';

function App(): React.JSX.Element {
  const [loading, setLoading] = useState(true);

  return (
    <SafeAreaView style={{ flex: 1 }}>
      <StatusBar barStyle="light-content" backgroundColor="#0f172a" />

      {loading && (
        <View style={styles.loaderContainer}>
          <ActivityIndicator size="large" color="#ffffff" />

          <Text style={styles.loadingText}>
            Loading Toolonex...
          </Text>
        </View>
      )}

      <WebView
        source={{ uri: Config.WEB_URL }}
        javaScriptEnabled={true}
        domStorageEnabled={true}
        startInLoadingState={true}
        originWhitelist={['*']}
        mixedContentMode="always"
        onLoadEnd={() => setLoading(false)}
      />
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  loaderContainer: {
    position: 'absolute',
    zIndex: 999,
    width: '100%',
    height: '100%',
    backgroundColor: '#0f172a',
    justifyContent: 'center',
    alignItems: 'center',
  },

  loadingText: {
    marginTop: 15,
    color: '#ffffff',
    fontSize: 18,
    fontWeight: '600',
  },
});

export default App;
```

---

# Internet Permission

Open:

```text
android/app/src/main/AndroidManifest.xml
```

Add above `<application>`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

---

# Run Project

## Start Metro

Terminal 1:

```bash
npx react-native start
```

## Run Android App

Terminal 2:

```bash
adb reverse tcp:8081 tcp:8081
npx react-native run-android
```

---

# Add App Icon

## Create Assets Folder

```bash
mkdir assets
```

Copy icon:

```text
assets/icon.png
```

---

## Configure Assets

Create:

```text
react-native.config.js
```

Add:

```js
module.exports = {
  assets: ['./assets'],
};
```

---

## Link Assets

```bash
npx react-native-asset
```

---

# Build APK

## Debug APK

```bash
cd android
./gradlew assembleDebug
```

APK Location:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

---

## Release APK

```bash
cd android
./gradlew assembleRelease
```

APK Location:

```text
android/app/build/outputs/apk/release/app-release.apk
```

---

# Uninstall Existing App

```bash
adb uninstall com.ap
```

---

# Clean Build

```bash
cd android
./gradlew clean
cd ..
```

---

# Reset Metro Cache

```bash
npx react-native start --reset-cache
```

---

# Useful Commands

## Check Devices

```bash
adb devices
```

## Restart ADB

```bash
adb kill-server
adb start-server
```

## Check Node Version

```bash
node -v
```

## Check Java Version

```bash
java -version
```

---

# Troubleshooting

## White Screen

- Check website URL
- Verify internet permission
- Verify HTTPS support

## Metro Not Connecting

Run:

```bash
adb reverse tcp:8081 tcp:8081
```

## App Icon Not Updating

Uninstall old app:

```bash
adb uninstall com.ap
```

Then rebuild.

---

# Tech Stack

- React Native
- TypeScript
- React Native WebView
- React Native Config
- Android SDK

---

# Author

Vikrant Yadav