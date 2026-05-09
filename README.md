# ForumJob Mobile Client

This repository contains the **mobile client app** for the
[forumjobserver](https://github.com/) backend project in your repositories.

## About this repository

This is a Flutter application that provides the mobile experience for ForumJob.
It is intended to connect to the `forumjobserver` API and handle common client-side flows such as:

- user sign in / sign up
- browsing forum or job-related content
- creating and interacting with posts
- profile and account-related screens

## Project structure (high level)

- `lib/` - main Flutter/Dart application source code (UI, state, features)
- `assets/` - app assets such as images, icons, and static resources
- `android/` - Android platform project files
- `ios/` - iOS platform project files
- `test/` - unit/widget tests

## Getting started

1. Install Flutter SDK.
2. Run `flutter pub get`.
3. Configure API/base URL to point to your `forumjobserver` deployment.
4. Run the app with `flutter run`.

## Notes

- This repo is focused on the mobile frontend.
- Backend APIs, business rules, and persistence are handled in the `forumjobserver` repository.
