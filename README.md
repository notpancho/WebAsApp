# WebAsApp

A simple, lightweight Android application that converts a website into a standalone app experience. The application is designed to be "locked" to a specific URL, preventing users from navigating away via an address bar.

## Features

- **Locked URL**: No address bar or external navigation controls.
- **Immersive Experience**: Full-screen WebView with edge-to-edge support.
- **Back Navigation**: Integrated with Android's system back button to navigate within the website's history.
- **Modern Web Support**: JavaScript and DOM Storage enabled by default.
- **Easy Configuration**: Set the target website via a simple string resource.

## Getting Started

### Prerequisites

- Android Studio Jellyfish or newer.
- Android SDK 35 (Target API).

### Configuration

To change the website that the app loads:

1. Open `app/src/main/res/values/strings.xml`.
2. Locate the `default_url` string.
3. Replace the value with your desired URL.

```xml
<string name="default_url">https://your-website.com</string>
```

### Building the APK

1. Open the project in Android Studio.
2. Go to **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
3. Once the build is complete, you can find the APK in the `app/build/outputs/apk/debug/` directory.

## License

This project is open-source and available under the [MIT License](LICENSE).
