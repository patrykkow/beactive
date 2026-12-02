<p align="center">
  <img src="docs/icon.png" width="112" alt="BeActive app icon">
</p>

<h1 align="center">BeActive</h1>

<p align="center">
  Android app for recording and analysing running and cycling workouts.<br>
  Engineering thesis project – BEng in Mobile Application Programming, WSB Merito University Wrocław, 2024.
</p>

<p align="center">
  <img src="docs/design/01-setup.png" width="240" alt="Setup screen design">
  &nbsp;
  <img src="docs/design/02-tracking.png" width="240" alt="Tracking screen design">
  &nbsp;
  <img src="docs/design/03-statistics.png" width="240" alt="Statistics screen design">
</p>
<p align="center"><sub>Screen designs made in Photoshop for the thesis. The implemented screens follow them in a simplified form; the UI is in Polish.</sub></p>

BeActive records a workout with GPS, draws the route on Google Maps and keeps a history of workouts with statistics. The thesis, *Projekt i implementacja aplikacji mobilnej do monitorowania aktywności fizycznej użytkownika w środowisku Android* (Design and implementation of a mobile application for monitoring users' physical activity on Android), covers a comparison with Strava, Endomondo, Komoot and Bikemap, the UI design and the implementation.

## Features

- **Background GPS tracking** – a foreground service keeps recording the route with the screen off (high-accuracy location every 5 s). Its notification shows the elapsed time and has a pause/resume action.
- **Route on the map** – the path is drawn live as a polyline on Google Maps. When the workout ends, a snapshot of the whole route is stored with it.
- **Workout history** – date, duration, distance, average speed and calories for every workout, sortable by each of them.
- **Statistics** – total time, distance and calories, the average speed, and a bar chart of average speed per workout with a tap-to-inspect marker.
- **First-run setup** – name and weight are asked once (the weight feeds the calorie estimate) and can be changed in settings.
- **Permissions** – location access, including background location on Android 10+, is requested with EasyPermissions.
- Landscape layouts for the tracking and statistics screens.

## Architecture

Single activity with the Navigation Component and MVVM. Fragments observe `LiveData` from the ViewModels, the repository wraps the Room DAO, and Hilt injects the database, the DAO, `SharedPreferences` and the tracking service's location client and notification.

```mermaid
flowchart TD
    MA["MainActivity"] --> SF["SetupFragment"] & RF["RunFragment"] & TF["TrackingFragment"] & STF["StatisticsFragment"] & SEF["SettingsFragment"]
    TF <--> TS["TrackingService<br/>foreground GPS tracking"]
    RF --> MVM["MainViewModel"]
    TF --> MVM
    STF --> SVM["StatisticsViewModel"]
    MVM --> REPO["MainRepository"]
    SVM --> REPO
    REPO --> DAO["RunDAO"]
    DAO --> DB[("Room database")]
    SF & SEF --> SP[("SharedPreferences")]
```

## Tech stack

| Area | Used |
|---|---|
| Language | Kotlin 1.3, Coroutines |
| Architecture | MVVM, ViewModel, LiveData, Navigation Component with Safe Args |
| Storage | Room (route snapshot stored as PNG through a type converter), SharedPreferences |
| Dependency injection | Dagger Hilt |
| Maps and location | Google Maps SDK for Android, Fused Location Provider |
| UI | Material Components, MPAndroidChart, Glide |
| Other | EasyPermissions, Timber |

## Testing in the emulator

![BeActive tracking a simulated GPS route in the Android emulator](docs/emulator.png)

Tracking was tested in the Android emulator by replaying a GPS route through its extended controls (Location → Routes).

## Building

The project was written for Android Gradle Plugin 4.2, Gradle 6.7.1 and Kotlin 1.3.72 (compile and target SDK 29); newer Android Studio releases may ask to upgrade the build files.

1. Create an API key for **Maps SDK for Android** in the [Google Cloud Console](https://console.cloud.google.com/apis/credentials) and restrict it to the app's package name and your signing certificate.
2. Add it to `local.properties` in the project root (the file is git-ignored):
   ```properties
   MAPS_API_KEY=your-api-key
   ```
3. Run the `app` configuration on a device or an emulator with Google Play services.

## Acknowledgements

BeActive is based on Philipp Lackner's “Running App” tutorial (2020), which provides the tracking service, the Room schema and the MVVM structure. The branding, visual design and Polish UI were made for the thesis.
