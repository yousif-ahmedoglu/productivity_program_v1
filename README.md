# Task Terminal

I started this project to bring task management and team communication into a single tablet-friendly application.

I built it using Flutter and Firebase. The initial version focused on the layout and navigation. I later added user accounts, task groups and communication between users.

## Features

- Account registration and email verification
- Task groups stored in Cloud Firestore
- Team contacts and private messaging
- Voice message recording and playback
- User preferences and settings

## Development

The application is still under development. I use Riverpod for state management and GoRouter for navigation.

Most of the application code is organized under `lib/features`, with shared models and services under `lib/core`.

## Running locally

1. Install Flutter.
2. Run `flutter pub get`.
3. Configure your Firebase project using `flutterfire configure`.
4. Run `flutter run` with a supported device connected.
