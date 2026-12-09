# Weather Android Application

![Weather App](https://github.com/skishore04/Weather-Android-Application/assets/108078148/340547ad-15bb-457f-a127-f622abef995f)

## Executive Summary
The **Weather-Android-Application** is a native Android weather forecasting application built to provide users with real-time meteorological data, hourly forecasts, and location-based weather updates. The app solves the problem of quick and convenient weather monitoring through a clean, modern user interface, automatic device geolocation, and manual city search capabilities.

---

## Key Features & Tech Stack Table

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| UI / View | Android XML Layouts, ConstraintLayout, Material Design | User interface design, cards, input fields, and widgets. |
| Architecture | Native Android Activities (`MainActivity`, `SplashPage`) | Screen navigation and lifecycle management. |
| Networking | Android Volley (`JsonObjectRequest`) | Asynchronous HTTP requests to fetch weather JSON data. |
| Image Loading | Picasso | Efficient asynchronous loading of weather condition icons. |
| Location Services | Google Play Services Location (`FusedLocationProviderClient` / `LocationManager`) | Acquiring device coordinates (Fine and Coarse location permissions). |
| Data Adapter | RecyclerView & WeatherRVAdapter | Displaying horizontal/vertical lists of hourly forecast items. |

---

## System Architecture

The project follows a traditional MVC/MVVM-adjacent native Android structure within the `app/src/main/java/com/example/weatherapplication/` package:

```text
com.example.weatherapplication/
├── SplashPage.java         # Initial launch screen with a timed delay handler
├── MainActivity.java       # Core logic controller (Location handling, API calls, UI binding)
├── WeatherRVAdapter.java   # RecyclerView adapter binding forecast data to UI cards
└── WeatherRVModel.java     # Data model representing hourly weather attributes
```

### Component Interactions
1. **SplashPage**: Displays the application branding on startup for 5 seconds before transitioning via an `Intent` to `MainActivity`.
2. **MainActivity**: 
   - Requests runtime location permissions (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`).
   - Fetches current weather and forecasts via Volley based on GPS coordinates or manual search input.
   - Updates temperature, condition descriptions, and binds hourly forecasts to the `RecyclerView` using `WeatherRVAdapter` and `WeatherRVModel`.

---

## API Endpoints Reference Table

| Method | Route / Service | Description | Parameters / Auth |
| :--- | :--- | :--- | :--- |
| GET | Network Weather API (via Volley) | Fetches current weather and forecast JSON payloads | City Name or Latitude/Longitude coordinates |
| GET | Picasso Image CDN (`http:`) | Retrieves remote weather condition icons | Icon URL string parsed from weather data |

---

## Local Setup & Environment Variables Guide

### Prerequisites
- **Android Studio** (Flamingo / Hedgehog or newer recommended)
- **Android SDK** (Compile SDK 33, Minimum SDK 21, Target SDK 33)
- **Java Development Kit (JDK)** (Java 8 compatibility)

### Step-by-Step Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/skishore04/Weather-Android-Application.git
   ```
2. Open Android Studio and select **Open an Existing Project**, then navigate to the cloned directory.
3. Sync the project with Gradle files to download all dependencies (`androidx`, `volley`, `picasso`, `play-services-location`).
4. Connect an Android device with developer options enabled or configure an Android Virtual Device (AVD Emulator with Google Play services).
5. Click **Run 'app'** (`Shift + F10`) to build and launch the application.

### Environment Variables
*Note: This project does not require external environment variables or local properties files for basic execution out-of-the-box.*