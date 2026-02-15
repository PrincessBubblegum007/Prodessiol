# 🌤️ WeatherApp - Weather Forecast Application

A cross-platform weather application built with **React Native + Expo**, supporting iOS, Android, and Web.

![React Native](https://img.shields.io/badge/React%20Native-0.81-blue)
![Expo](https://img.shields.io/badge/Expo-~54.0-000020)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 📱 Features

- ✅ **Real-time Weather** - Display current temperature, feels like, humidity, wind speed, etc.
- ✅ **24-Hour Forecast** - Hourly weather trend charts
- ✅ **7-Day Forecast** - Week-ahead weather predictions
- ✅ **GPS Location** - Auto-detect current location weather
- ✅ **Reverse Geocoding** - Display city names
- ✅ **Unit Toggle** - Support Celsius (°C) and Fahrenheit (°F)
- ✅ **Data Visualization** - Temperature trends with Victory charts
- ✅ **Pull to Refresh** - Real-time weather data updates
- ✅ **Cross-Platform** - iOS, Android, and Web support

---

## 🚀 Quick Start

### Prerequisites

Make sure you have installed:

- **Node.js** (v18 or higher) - [Download](https://nodejs.org/)
- **npm** or **yarn** - Package manager
- **Git** - Version control

### Installation Steps

#### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/profskill_group14.git
cd profskill_group14
```

#### 2️⃣ Install Dependencies

```bash
npm install
```

Or using yarn:

```bash
yarn install
```

#### 3️⃣ Start the Project

```bash
npm start
```

After starting, you'll see the Expo development menu:

```
› Metro waiting on exp://192.168.x.x:8081
› Scan the QR code above with Expo Go (Android) or the Camera app (iOS)

› Web is waiting on http://localhost:8081

› Press a │ open Android
› Press w │ open web
› Press i │ open iOS
```

---

## 📲 Run on Different Platforms

### 🌐 Web Version (Recommended for Beginners)

**The easiest way, no emulator installation required**

```bash
npm start
# Then press 'w' key, or visit http://localhost:8081 directly
```

The browser will automatically open the app.

> ⚠️ **Note**: Web version GPS location may be restricted by browser security policies. Use mobile devices to test full functionality.

---

### 📱 Android

#### Method 1: Using Android Emulator

1. Install [Android Studio](https://developer.android.com/studio)
2. Create an Android Virtual Device (AVD)
3. Start the emulator
4. Run command:

```bash
npm run android
```

#### Method 2: Using Physical Device (Recommended)

1. Install [Expo Go](https://expo.dev/client) app on your phone
2. Ensure phone and computer are on the same WiFi network
3. Run `npm start`
4. Scan the QR code in terminal with Expo Go

---

### 🍎 iOS (macOS Only)

#### Method 1: Using iOS Simulator

1. Install [Xcode](https://apps.apple.com/us/app/xcode/id497799835)
2. Run command:

```bash
npm run ios
```

#### Method 2: Using Physical Device

1. Install [Expo Go](https://apps.apple.com/app/expo-go/id982107779) on iPhone
2. Run `npm start`
3. Scan the QR code with Camera app

---

## 📂 Project Structure

```
profskill_group14/
├── app/                        # Application pages
│   ├── index.js               # Main page (Weather App)
│   ├── _layout.tsx            # Root layout
│   ├── modal.tsx              # Modal page
│   └── (tabs)/                # Tab navigation
│       ├── index.tsx          # Home (Example)
│       └── explore.tsx        # Explore (Example)
│
├── weather/                    # Weather module ⭐
│   ├── openMeteo.js           # API calls and utilities
│   ├── useLocation.js         # GPS location Hook
│   ├── useWeather.js          # Weather data management Hook
│   ├── CurrentCard.js         # Current weather card
│   ├── ChartCard.js           # Chart card
│   ├── HeaderBar.js           # Header bar
│   ├── SegmentedTabs.js       # Segmented control
│   └── 📚 Documentation/
│       ├── README.md                      # Documentation index
│       ├── LEARNING_SUMMARY.md            # Learning summary
│       ├── LOCATION_DATA_LAYER_GUIDE.md   # Detailed guide
│       ├── HANDS_ON_TUTORIAL.md           # Hands-on tutorial
│       └── QUICK_REFERENCE.md             # Quick reference
│
├── components/                 # Common components
│   ├── themed-text.tsx        # Themed text
│   ├── themed-view.tsx        # Themed view
│   └── ui/                    # UI components
│
├── constants/                  # Constants
│   └── theme.ts               # Theme configuration
│
├── assets/                     # Static assets
│   └── images/                # Images
│
├── package.json               # Project dependencies
├── app.json                   # Expo configuration
├── tsconfig.json              # TypeScript configuration
└── README.md                  # Project documentation (this file)
```

---

## 🛠️ Available Commands

| Command                 | Description                    |
| ----------------------- | ------------------------------ |
| `npm start`             | Start Expo development server  |
| `npm run android`       | Run on Android                 |
| `npm run ios`           | Run on iOS                     |
| `npm run web`           | Run in browser                 |
| `npm run lint`          | Run code linting               |
| `npm test`              | Run tests (if configured)      |
| `npm run reset-project` | Reset project to initial state |

---

## 🌍 API Information

This project uses **Open-Meteo API** for weather data:

- **Free & Open Source**: No registration or API key required
- **Data Sources**: Multiple global meteorological agencies
- **Update Frequency**: Hourly updates
- **Supported Data**: Temperature, precipitation, wind speed, humidity, weather codes, etc.
- **Official Docs**: https://open-meteo.com/en/docs

### Example API Request

```
https://api.open-meteo.com/v1/forecast?
  latitude=39.9042&
  longitude=116.4074&
  current=temperature_2m,apparent_temperature,wind_speed_10m&
  hourly=temperature_2m,precipitation_probability&
  daily=temperature_2m_max,temperature_2m_min&
  timezone=auto
```

---

## 📖 Developer Documentation

If you're a project collaborator, check out the detailed documentation in the `weather/` folder:

### 📚 Documentation Index

1. **[weather/README.md](./weather/README.md)** - Documentation navigation and index
2. **[weather/LEARNING_SUMMARY.md](./weather/LEARNING_SUMMARY.md)** - Learning summary and overview ⭐
3. **[weather/LOCATION_DATA_LAYER_GUIDE.md](./weather/LOCATION_DATA_LAYER_GUIDE.md)** - Detailed technical guide
4. **[weather/HANDS_ON_TUTORIAL.md](./weather/HANDS_ON_TUTORIAL.md)** - Hands-on tutorial
5. **[weather/QUICK_REFERENCE.md](./weather/QUICK_REFERENCE.md)** - Quick reference card

### 🎯 Development Role Division

| Module                    | Responsibilities                         | Core Files                                                                    |
| ------------------------- | ---------------------------------------- | ----------------------------------------------------------------------------- |
| **Location & Data Layer** | GPS location, API calls, data processing | `weather/openMeteo.js`<br>`weather/useLocation.js`<br>`weather/useWeather.js` |
| **UI Layer**              | Interface display, user interaction      | `app/index.js`<br>`weather/CurrentCard.js`<br>`weather/ChartCard.js`          |
| **Components**            | Common component development             | `components/`                                                                 |

---

## 🐛 Troubleshooting

### Q1: Port already in use after running `npm start`?

**Solution:**

```bash
# Windows
Get-Process -Name node | Stop-Process -Force

# macOS/Linux
killall node

# Then restart
npm start
```

---

### Q2: Cannot get GPS location on Web?

**Reason:** Browser security policies may block GPS access.

**Solutions:**

- Use HTTPS (instead of HTTP)
- Manually allow location permissions in browser
- Use Android/iOS emulator for testing

---

### Q3: Android emulator won't connect?

**Solution:**

```bash
# Check ADB connection
adb devices

# Restart ADB
adb kill-server
adb start-server

# Run again
npm run android
```

---

### Q4: Dependency installation failed?

**Solution:**

```bash
# Clear cache
npm cache clean --force

# Remove node_modules and lock file
rm -rf node_modules package-lock.json

# Reinstall
npm install
```

---

### Q5: Can't find iOS simulator?

**Solution:**

```bash
# Ensure Xcode is installed
xcode-select --install

# List available simulators
xcrun simctl list devices

# Manually start simulator
open -a Simulator
```

---

## 🔧 Tech Stack

| Technology         | Version | Purpose                             |
| ------------------ | ------- | ----------------------------------- |
| **React Native**   | 0.81.5  | Cross-platform mobile app framework |
| **Expo**           | ~54.0   | React Native development toolchain  |
| **Expo Router**    | ~6.0    | File-based routing system           |
| **React**          | 19.1.0  | UI framework                        |
| **TypeScript**     | ~5.9    | Type safety                         |
| **Victory Native** | ^41.20  | Data visualization charts           |
| **Expo Location**  | ~19.0   | GPS location services               |

---

## 📱 Screenshots

> TODO: Add application screenshots

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork this repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Standards

- Use ESLint for code linting: `npm run lint`
- Follow the project's code style
- Add documentation for new features
- Write clear commit messages

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details

---

## 👥 Team Members

**Group 14 - ProfSkill Project**

- Location & Data Layer Team
- UI Layer Team
- Components Team

---

## 📞 Contact Us

- **Project Repository**: https://github.com/your-username/profskill_group14
- **Issue Tracker**: [Submit Issue](https://github.com/your-username/profskill_group14/issues)

---

## 🙏 Acknowledgments

- [Open-Meteo](https://open-meteo.com/) - Free weather API provider
- [Expo](https://expo.dev/) - Excellent React Native development tools
- [Victory](https://formidable.com/open-source/victory/) - Powerful data visualization library

---

## 📝 Changelog

### v1.0.0 (2026-01-30)

- ✨ Initial release
- ✅ Basic weather functionality implemented
- ✅ GPS location support
- ✅ Temperature charts added
- ✅ Complete project documentation

---

**Happy Coding! 🎉**

For more development documentation, see [weather/README.md](./weather/README.md).
