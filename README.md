# SkyCast Weather App

A responsive weather dashboard built with vanilla HTML, CSS and JavaScript. It uses the free [Open-Meteo](https://open-meteo.com/) forecast and geocoding APIs, so no API key or backend server is required.

## Features

- Current temperature, feels-like temperature and conditions
- Humidity, wind speed, UV index and precipitation chance
- 24-hour hourly forecast and 7-day forecast
- Search for cities around the world
- Optional browser geolocation
- Celsius / Fahrenheit toggle
- Responsive mobile and desktop layout
- Installable web app manifest
- Android APK build through GitHub Actions

## Run locally in Visual Studio Code

1. Install [Node.js 20 LTS](https://nodejs.org/) and [Visual Studio Code](https://code.visualstudio.com/).
2. Clone this repository and open the folder in VS Code.
3. Open **Terminal → New Terminal** and run:

```bash
npm install
npm run dev
```

4. Open the local URL printed by Vite (normally http://localhost:5173).

To create a production web build:

```bash
npm run build
npm run preview
```

The production files are created in the `dist/` folder.

## Build the Android app locally

You need Android Studio, Android SDK, and Java 17.

After cloning and installing dependencies:

```bash
npm run android:init
npm run android:sync
npm run android:open
```

Then use Android Studio to run the app on an emulator or connected Android device. The Android application ID is `com.surendrash2058.skycast`.

## Automatically generate an APK on GitHub

The workflow **Build SkyCast Android APK** runs when relevant app files are pushed to `main`, or when started manually.

To start it manually:

1. Open the repository's **Actions** tab.
2. Select **Build SkyCast Android APK**.
3. Select **Run workflow**.
4. Wait for the build to finish successfully.
5. Open the completed run and download the `SkyCast-Weather-APK` artifact.

The artifact contains `app-debug.apk`, which can be installed on an Android device. This is a debug APK for testing, not a Play Store release-signed APK.

## Deploy the web app with GitHub Pages

The existing workflow in `.github/workflows/deploy.yml` deploys the site when changes are pushed to `main`.

In **Settings → Pages**, set the source to **GitHub Actions**.

Website: https://surendrash2058-sudo.github.io/weather-/

## Data and privacy

Weather data comes from Open-Meteo. Location access is optional and only requested after the visitor presses **Use my location**. No API key is stored in this repository.
