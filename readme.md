# SuperAIP - Website to APK

Android WebView app that wraps your website into a native APK.

**Current Website:** https://www.superaip.com/

## How to Change the Website URL

Open this ONE file:

```
app/src/main/res/values/config.xml
```

Change the URL:

```xml
<string name="website_url">https://www.superaip.com/</string>
```

to your new URL, e.g.:

```xml
<string name="website_url">https://www.yournewsite.com/</string>
```

That's it! Build the APK and you're done.

## How to Build the APK

### Option 1: Android Studio (Recommended)
1. Install [Android Studio](https://developer.android.com/studio)
2. Open this folder as a project in Android Studio
3. Wait for Gradle sync to complete
4. Go to **Build > Build Bundle(s) / APK(s) > Build APK(s)**
5. APK will be at: `app/build/outputs/apk/debug/app-debug.apk`

### Option 2: Command Line
```bash
# Make sure ANDROID_HOME is set
./gradlew assembleDebug
```
APK will be at: `app/build/outputs/apk/debug/app-debug.apk`

### For Release APK (Play Store ready)
1. Generate a signing key:
   ```bash
   keytool -genkey -v -keystore release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias mykey
   ```
2. Add to `app/build.gradle` inside `android { }`:
   ```groovy
   signingConfigs {
       release {
           storeFile file('../release-key.jks')
           storePassword 'your-password'
           keyAlias 'mykey'
           keyPassword 'your-password'
       }
   }
   ```
3. Build: `./gradlew assembleRelease`

## Features
- Full WebView with JavaScript support
- Pull-to-refresh
- Progress bar while loading
- Back button navigates web history
- Offline error page with retry button
- File upload support
- External links (tel:, mailto:, whatsapp:) open in native apps
- Cookie support
- Zoom support

## Customization
- **App Name:** Change in `app/src/main/res/values/strings.xml`
- **App Icon:** Replace icons in `app/src/main/res/mipmap-*` and `drawable/ic_launcher_*`
- **Theme Color:** Change in `app/src/main/res/values/colors.xml`
- **Package ID:** Change `applicationId` in `app/build.gradle`
