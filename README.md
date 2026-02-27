# SmartMirror (MagicMirror²)

This repository contains a local instance of the **MagicMirror²** smart mirror platform. It has been customized, scanned for bugs, and cleaned up for reliable local deployment.

## Features

This SmartMirror is built to be modular and currently includes configurations for:
- 🕰️ **Clock**
- 📅 **Calendar** (US Holidays via iCal)
- 🎵 **Spotify Now Playing** (via `MMM-NowPlayingOnSpotify`)
- ⛅ **Current Weather & Forecast** (via OpenWeatherMap)
- 📰 **News Feed** (New York Times RSS)
- 💬 **Compliments** (Dynamic lower-third text)

## Setup Instructions

### 1. Clone the Repository
```bash
git clone https://github.com/starksid3000/SmartMirror.git
cd SmartMirror
```

### 2. Install Dependencies
This project excludes the `node_modules` directory from version control to keep the repository lightweight. You must install the required dependencies before running:

```bash
npm install
```

*(Note: During installation, some sub-modules like fonts and vendor libraries will also be installed automatically via postinstall scripts).*

### 3. Application Configuration
The configuration file is located at `config/config.js`. 

**Important:** To use weather functionalities, you will need to replace the placeholder `YOUR_OPENWEATHER_API_KEY` in `config/config.js` with a valid API key from [OpenWeatherMap](https://openweathermap.org/api).

### 4. Running the Application
To launch the SmartMirror interface locally on the current screen (using Electron):
```bash
npm start
```

If you only want to run the background server (e.g., to view it on a web browser on another computer via `http://localhost:8080`):
```bash
npm run server
```

## Recent Fixes
Several core files (`js/main.js`, `js/app.js`, `js/translator.js`, `js/loader.js`) have been patched to fix issues with DOM rendering conditionals, duplicate logic, premature graceful shutdown exits, and translation fallbacks.
