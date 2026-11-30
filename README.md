# MONETA — Android + Web

MONETA is a Flutter personal finance planner with a dark premium interface.

## Platforms
- Android APK
- Web app (deploy the `build/web` output to a static hosting service)

## Features in this starter
- Dashboard, income and expense tracking
- Monthly budget
- Savings goals
- Local offline storage on Android and Web using SharedPreferences
- INR formatting
- AI Coach screen placeholder (not connected to an AI service)

## Build
Generate platform folders and fetch packages:
```bash
flutter create --platforms=android,web --org com.moneta .
flutter pub get
```
Android APK:
```bash
flutter build apk --debug
```
Web:
```bash
flutter build web --release
```

## Notes
Data is stored locally on each device/browser. It does not sync automatically between Android and Web. Clearing browser site data may erase locally stored Web data. The AI Coach UI is a placeholder and requires a secure backend/API integration before it can provide live AI responses.
