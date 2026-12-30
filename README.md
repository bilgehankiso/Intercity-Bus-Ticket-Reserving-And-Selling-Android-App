# Intercity Bus Ticket Reservation Android App

## Project Overview

An Android coursework application for searching intercity bus trips, selecting seats, and managing reservations.

## Features and Flow

- Searches trips by origin, destination, and departure/return dates.
- Displays matching trips and supports seat selection and reservation screens.
- Includes account registration/login, ticket lookup, cancellation, and password-change activities.
- Admin activities add/delete buses and trips.

## Technology Stack

- Java and Android; compile/target SDK 30, minimum SDK 16.
- Android Gradle Plugin 4.1.1 and Gradle Wrapper 6.5.
- Firebase Authentication, Realtime Database, and Firebase Messaging; AndroidX and Material Components.

## Repository Structure

- `app/src/main/java/com/example/intercitybusticketapp/`: search, trip, seat, ticket, account, and admin
  activities and data models.
- `app/src/main/res/`: layouts and application resources.
- `app/src/test/` and `app/src/androidTest/`: generated sample test classes.
- `app/build.gradle`, `gradlew`, and `settings.gradle`: Android build configuration.

## Setup and Run

Open the project in Android Studio with an SDK containing API 30. Configure the Firebase Android application
and add `google-services.json` under `app/`; it is not included in this repository. Build and run with:

```sh
./gradlew assembleDebug
./gradlew test
```

## Architecture and Integrations

The activities query and update trip, bus, user, and ticket data in Firebase Realtime Database; Firebase
Authentication supports account flows. Firebase Messaging is declared as a dependency. The launcher is
`MainActivity`.

## Roadmap and Known Limitations

- Source TODO comments remain in trip/bus workflows, including return-trip and management paths.
- The included Android test classes are template tests rather than reservation-flow tests.
- The app's minimum SDK is 16; compatibility should be checked against the Firebase/Android toolchain used to
  build it.

## Verification Required

Firebase configuration, data schema/rules, and messaging configuration are not included. The available Git
history contains only the initial snapshot.
