# Build and Release Commands

---

# Run Development App

## Start Metro Server

Terminal 1:

```bash
npx react-native start
```

---

## Run Android App

Terminal 2:

```bash
adb reverse tcp:8081 tcp:8081
npx react-native run-android
```

---

# Clean Project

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

# Build Debug APK

```bash
cd android
./gradlew assembleDebug
```

APK Location:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

---

# Build Release APK

```bash
cd android
./gradlew assembleRelease
```

APK Location:

```text
android/app/build/outputs/apk/release/app-release.apk
```

---

# Build Android App Bundle (Play Store)

```bash
cd android
./gradlew bundleRelease
```

AAB Location:

```text
android/app/build/outputs/bundle/release/app-release.aab
```

---

# Install APK Using ADB

```bash
adb install android/app/build/outputs/apk/release/app-release.apk
```

---

# Uninstall Existing App

```bash
adb uninstall com.ap
```

Replace `com.ap` with your package name.

---

# Check Connected Devices

```bash
adb devices
```

---

# Restart ADB Server

```bash
adb kill-server
adb start-server
```

---

# Generate Signed Release APK

## Generate Keystore

```bash
keytool -genkeypair -v -storetype PKCS12 -keystore app-release-key.keystore -alias app-key -keyalg RSA -keysize 2048 -validity 10000
```

---

## Move Keystore

Move file to:

```text
android/app/app-release-key.keystore
```

---

## Create `gradle.properties`

Open:

```text
android/gradle.properties
```

Add:

```properties
MYAPP_UPLOAD_STORE_FILE=app-release-key.keystore
MYAPP_UPLOAD_KEY_ALIAS=app-key
MYAPP_UPLOAD_STORE_PASSWORD=yourpassword
MYAPP_UPLOAD_KEY_PASSWORD=yourpassword
```

---

## Configure Signing

Open:

```text
android/app/build.gradle
```

Add inside `android {}`:

```gradle
signingConfigs {
    release {
        storeFile file(MYAPP_UPLOAD_STORE_FILE)
        storePassword MYAPP_UPLOAD_STORE_PASSWORD
        keyAlias MYAPP_UPLOAD_KEY_ALIAS
        keyPassword MYAPP_UPLOAD_KEY_PASSWORD
    }
}

buildTypes {
    release {
        signingConfig signingConfigs.release
        minifyEnabled false
        proguardFiles getDefaultProguardFile("proguard-android.txt"), "proguard-rules.pro"
    }
}
```

---

# Build Signed Release APK

```bash
cd android
./gradlew assembleRelease
```

---

# Build Signed AAB

```bash
cd android
./gradlew bundleRelease
```

---

# APK Output

```text
android/app/build/outputs/apk/release/app-release.apk
```

---

# AAB Output

```text
android/app/build/outputs/bundle/release/app-release.aab
```