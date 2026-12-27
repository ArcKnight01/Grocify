<h1 align="center">Grocify</h1>

<p align="center">
  <a href="https://developer.android.com/studio"><img src="https://img.shields.io/badge/Android%20Studio-Android-3DDC84?logo=android" alt="Android Studio" /></a>
  <a href="https://developer.android.com/studio/write/java8-support"><img src="https://img.shields.io/badge/Java-8-007396" alt="Java 8" /></a>
  <a href="https://gradle.org/"><img src="https://img.shields.io/badge/Gradle-7.2-02303A" alt="Gradle 7.2" /></a>
</p>

**Key Dependencies:** [Android Gradle Plugin](https://developer.android.com/build/releases/about-agp), [AndroidX](https://developer.android.com/jetpack/androidx), [Firebase](https://firebase.google.com/docs/android/setup)

**Documentation:** [EZ-Shop / Grocify project portfolio](https://www.aidanrc.com/ez-shop-llc-start-up/)

An Android Studio prototype exploring grocery-store mapping and shopping workflows.

## Table of Contents

- [Description](#description)
- [Software Architecture](#software-architecture)
- [Dependencies](#dependencies)
- [Installation](#installation)
- [Build](#build)
- [Usage](#usage)
- [Configuration](#configuration)
- [Authors and Contributors](#authors-and-contributors)
- [References](#references)
- [License](#license)

## Description

A grocery store mapping service written in Java (Android Studio).

Created February 2022.

Grocify was the MIT Blueprint Hackathon prototype related to [EZ-Shop](https://www.aidanrc.com/ez-shop-llc-start-up/). The archived Android project includes a product list, search and item views, a map activity, and integration with Firebase. It is a historical prototype rather than an actively deployed grocery service.

## Software Architecture

- **Operating System:** Android (declared minimum SDK 23, target SDK 32).
- **Language:** Java 8 (source and target compatibility as configured).
- **Key Libraries:** AndroidX, Material Components, Picasso, Gson and Firebase.
- **Runtime Orchestration:** [MainActivity.java](app/src/main/java/com/example/blueprint/MainActivity.java) is the launcher activity, with related list, item and map activities.

### Key Modules

- [`MainActivity.java`](app/src/main/java/com/example/blueprint/MainActivity.java): Main activity and navigation between app screens.
- [`SecondActivity.java`](app/src/main/java/com/example/blueprint/SecondActivity.java): Product-list screen and user interactions leading to the map activity.
- [`ThirdActivity.java`](app/src/main/java/com/example/blueprint/ThirdActivity.java): A separate app activity.
- [`MapActivity.java`](app/src/main/java/com/example/blueprint/MapActivity.java): Map activity and return navigation.
- [`FoodItemActivity.java`](app/src/main/java/com/example/blueprint/FoodItemActivity.java): Individual food-item view.
- [`FoodListAdapter.java`](app/src/main/java/com/example/blueprint/FoodListAdapter.java): RecyclerView adapter for filtering, sorting and displaying food items.
- [`ObjectSerializer.java`](app/src/main/java/com/example/blueprint/ObjectSerializer.java): Serialization helpers for app data.

### File Structure

<details>
<summary>Repository file structure</summary>

```text
Grocify/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/blueprint/
│   │   ├── res/layout/
│   │   ├── assets/
│   │   └── AndroidManifest.xml
│   └── build.gradle
├── gradle/wrapper/
├── build.gradle
├── gradlew
├── gradlew.bat
├── settings.gradle
└── README.md
```

</details>

## Dependencies

The versions below are declared in the original Gradle configuration, not a claim of compatibility with the latest tools.

- Android Gradle Plugin 7.1.1; Gradle wrapper 7.2.
- SDK compile/target 32, minimum 23.
- AndroidX AppCompat 1.3.0, ConstraintLayout 2.0.4, Material Components 1.4.0.
- Picasso 2.71828, Gson 2.9.0.
- Firebase Analytics 20.1.0 and Realtime Database 20.0.3.

See [app/build.gradle](app/build.gradle) and [build.gradle](build.gradle) for the declared dependencies.

## Installation

### 1. Prepare the Android toolchain

Install Android Studio with the original Android SDK 32 and a JDK suitable for Android Gradle Plugin 7.1 (JDK 11 as documented in the [AGP release notes](https://developer.android.com/build/releases/agp-7-1-0-release-notes)).

### 2. Clone and open the project

```bash
git clone https://github.com/ArcKnight01/Grocify.git
cd Grocify
```

Open the directory as an existing Android Studio project and use the included Gradle wrapper to resolve the declared dependencies. The original Firebase project is an external service; current availability is not established.

## Build

The app module is configured in [app/build.gradle](app/build.gradle). With the original compatible SDK and toolchain, the standard Gradle debug build target is:

```bash
./gradlew assembleDebug
```

This command has not been verified against the historical project in the current environment.

## Usage

### Android application

The original application starts from the launcher activity defined in [AndroidManifest.xml](app/src/main/AndroidManifest.xml). The project contains screens for browsing products, viewing individual food items and displaying the map. Current functionality, Firebase access and installation on current Android devices have not been verified.

## Configuration

- [app/build.gradle](app/build.gradle): Android SDK and application dependencies.
- [gradle-wrapper.properties](gradle/wrapper/gradle-wrapper.properties): Gradle wrapper distribution.
- [AndroidManifest.xml](app/src/main/AndroidManifest.xml): Application activities and permissions.

## Authors and Contributors

- [Aidan Carrier (ArcKnight01)](https://github.com/ArcKnight01) — repository owner and contributor.
- `edsumpena` — contributor credited in the original Git commit history.

## References

- [Android Studio project documentation](https://developer.android.com/studio/projects/)
- [Firebase Android setup](https://firebase.google.com/docs/android/setup)
- [EZ-Shop project portfolio](https://www.aidanrc.com/ez-shop-llc-start-up/)

## License

No project-level license is specified in this repository.
