# Project Setup & Development Instructions

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Initial Setup](#initial-setup)
3. [Project Structure](#project-structure)
4. [Running the App](#running-the-app)
5. [Building the App](#building-the-app)
6. [Development Workflow](#development-workflow)
7. [Testing](#testing)
8. [Localization](#localization)
9. [Troubleshooting](#troubleshooting)

---

## Prerequisites

Ensure you have the following installed on your machine:

- **Flutter SDK** (latest stable version)
  - [Download Flutter](https://flutter.dev/docs/get-started/install)
- **Dart SDK** (comes with Flutter)
- **Xcode** (for macOS and iOS development)
  - `xcode-select --install`
- **Android Studio** or **Android SDK** (for Android development)
- **Git** (for version control)
- **CocoaPods** (for iOS dependencies)
  - `sudo gem install cocoapods`

### Verify Installation
```bash
flutter doctor
```
Ensure all required components are installed and configured.

---

## Initial Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd mvp
```

### 2. Get Dependencies
```bash
flutter pub get
```

### 3. Generate Build Files
This project uses code generation for localization and other features:
```bash
flutter pub run build_runner build
```

### 4. Configure Environment
- Ensure your IDE (VS Code, Android Studio, Xcode) is properly configured
- Update Android SDK and iOS deployment target if needed

---

## Project Structure

```
mvp/
├── lib/                      # Dart source code
│   ├── main_development.dart  # Development entry point
│   ├── main_staging.dart      # Staging entry point
│   ├── main_production.dart   # Production entry point
│   ├── bootstrap.dart         # App initialization
│   ├── app/                   # App configuration and routing
│   ├── counter/               # Feature modules
│   │   ├── cubit/            # Business logic
│   │   └── view/             # UI components
│   └── l10n/                  # Localization files
│       └── arb/              # ARB translation files
├── test/                      # Unit and widget tests
├── android/                   # Android native code
├── ios/                       # iOS native code
├── macos/                     # macOS native code
├── windows/                   # Windows native code
├── web/                       # Web assets
├── pubspec.yaml              # Dependencies and configuration
├── analysis_options.yaml     # Lint rules
└── l10n.yaml                 # Localization configuration
```

---

## Running the App

### Development Flavor (Default)
```bash
flutter run --flavor development --target lib/main_development.dart
```

### Staging Flavor
```bash
flutter run --flavor staging --target lib/main_staging.dart
```

### Production Flavor
```bash
flutter run --flavor production --target lib/main_production.dart
```

### Run on Specific Device
```bash
flutter run -d <device-id> --flavor development --target lib/main_development.dart
```

### View Available Devices
```bash
flutter devices
```

---

## Building the App

### iOS
```bash
# Development
flutter build ios --flavor development --debug

# Staging
flutter build ios --flavor staging --debug

# Production
flutter build ios --flavor production --release
```

### Android
```bash
# Development
flutter build apk --flavor development

# Staging
flutter build apk --flavor staging

# Production (AAB for Play Store)
flutter build appbundle --flavor production
```

### macOS
```bash
flutter build macos --flavor production
```

### Windows
```bash
flutter build windows --flavor production
```

### Web
```bash
flutter build web --release
```

---

## Development Workflow

### 1. Creating a New Feature

Create a new feature module following the existing structure:
```
lib/
├── new_feature/
│   ├── cubit/
│   │   ├── new_feature_cubit.dart
│   │   └── new_feature_state.dart
│   ├── view/
│   │   ├── new_feature_page.dart
│   │   └── new_feature_view.dart
│   └── new_feature.dart
```

### 2. Code Generation
After modifying models or freezed classes:
```bash
flutter pub run build_runner build
```

Watch mode for continuous generation:
```bash
flutter pub run build_runner watch
```

### 3. Code Analysis
```bash
# Analyze the entire project
flutter analyze

# Format code
dart format lib/ test/

# Fix analyzable issues automatically
dart fix --apply
```

### 4. Dependency Management
Add new dependencies:
```bash
flutter pub add package_name
```

Update all dependencies:
```bash
flutter pub upgrade
```

Update specific dependency:
```bash
flutter pub upgrade package_name
```

---

## Testing

### Run All Tests
```bash
flutter test --coverage --test-randomize-ordering-seed random
```

### Run Specific Test File
```bash
flutter test test/path/to/test_file.dart
```

### Run Tests with Pattern
```bash
flutter test --name "counter"
```

### Generate Coverage Report
```bash
# Generate HTML coverage report
genhtml coverage/lcov.info -o coverage/

# View in browser
open coverage/index.html
```

### Unit Tests
Located in `test/` directory - test business logic and pure Dart functions.

### Widget Tests
Located in `test/` directory - test individual widgets and UI components.

---

## Localization

### Adding New Translations

1. **Edit ARB files** in `lib/l10n/arb/`:
   - `app_en.arb` - English (default)
   - Add new language file: `app_xx.arb` (where xx is language code)

2. **Example ARB structure:**
   ```json
   {
     "appTitle": "MVP App",
     "@appTitle": {
       "description": "Application title"
     },
     "welcomeMessage": "Welcome, {name}!",
     "@welcomeMessage": {
       "description": "Personalized welcome message",
       "placeholders": {
         "name": {
           "type": "String",
           "example": "John"
         }
       }
     }
   }
   ```

3. **Generate localizations:**
   ```bash
   flutter gen-l10n
   ```

4. **Use in code:**
   ```dart
   import 'package:flutter_gen/gen_l10n/app_localizations.dart';

   Text(AppLocalizations.of(context)!.appTitle)
   ```

---

## Troubleshooting

### Flutter Issues

**Problem:** "Flutter doctor" shows errors
- **Solution:** Run `flutter doctor -v` and follow the instructions for each issue

**Problem:** Dependency conflicts
- **Solution:** 
  ```bash
  flutter clean
  flutter pub get
  flutter pub upgrade
  ```

**Problem:** Code generation issues
- **Solution:**
  ```bash
  flutter clean
  flutter pub get
  flutter pub run build_runner clean
  flutter pub run build_runner build
  ```

### Platform-Specific Issues

**iOS:**
- Pod installation fails: `cd ios && rm -rf Pods Podfile.lock && pod install && cd ..`
- Xcode cache: `flutter clean && flutter pub get`

**Android:**
- Build fails: `./gradlew clean` in android directory
- Gradle sync issues: Invalidate caches in Android Studio

**macOS:**
- Code signing issues: Check Xcode build settings and provisioning profiles

### Performance Issues

- Use `--profile` mode for performance testing:
  ```bash
  flutter run --profile
  ```

- Use `--release` for final production builds:
  ```bash
  flutter run --release
  ```

---

## Common Commands Quick Reference

| Command | Purpose |
|---------|---------|
| `flutter pub get` | Install dependencies |
| `flutter pub upgrade` | Update dependencies |
| `flutter run -d <device>` | Run app on device |
| `flutter build <platform>` | Build for platform |
| `flutter test` | Run tests |
| `flutter analyze` | Check code quality |
| `dart format lib/` | Format code |
| `flutter pub run build_runner build` | Generate code |
| `flutter clean` | Clean build artifacts |
| `flutter doctor` | Check environment setup |

---

## Notes

- Always work on a feature branch: `git checkout -b feature/feature-name`
- Follow the BLoC pattern for state management
- Use freezed for immutable models
- Keep UI components in `view/` and business logic in `cubit/`
- Write tests for critical features
- Run analysis before committing code

---

## Support & Resources

- [Flutter Documentation](https://flutter.dev/docs)
- [Dart Documentation](https://dart.dev/guides)
- [Very Good CLI](https://github.com/VeryGoodOpenSource/very_good_cli)
- [BLoC Library](https://bloclibrary.dev/)
- [Freezed Package](https://pub.dev/packages/freezed)

---

**Last Updated:** January 2026
