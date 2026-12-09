# Mobile Applications Labs

This repository contains a complete collection of mobile applications developed for laboratory
exercises in the **Mobile Application Programming Course** at **UTM (Technical University of
Moldova)**. The projects are built with **Flutter** and **Dart** and cover the core topics of modern
mobile development: user interface design, application architecture, navigation between screens,
reusable components, state management and communication with a REST API.

The repository consists of:

- **4 standalone Flutter projects**, each corresponding to a laboratory work
- **A progressive application track**, where the Medical Appointment app is extended from a static
  UI to a state-managed application connected to a REST API
- **Individual documentation** for every project, describing its features, structure and usage

## Repository Architecture

The repository is organized as a collection of independent projects:

- Each project is maintained in its **own GitHub repository** and included here as a **Git submodule**.
- Each project can be **cloned, built and run independently** of the others.
- Each project has its **own `README.md`** describing its features, architecture and usage in detail.

This structure keeps every laboratory work self-contained while providing a single entry point to
the whole course.

## Laboratory Projects

### Discount Calculator App

- [discount-calculator-app](discount-calculator-app) — A Flutter application that calculates the
  final price of a product after applying a discount, introducing the basics of widgets, layouts,
  user input and form handling.

### Medical Appointment Application

The following projects form a single application track, where each laboratory work builds on the
previous one:

- [medical-appointment-ui](medical-appointment-ui) — The user interface of a medical appointment
  application, built from reusable widgets and organized into multiple screens with navigation.
- [medical-appointment-state-management](medical-appointment-state-management) — The same
  application extended with state management, separating the business logic from the presentation
  layer and keeping the UI in sync with the application data.
- [medical-appointment-rest-api](medical-appointment-rest-api) — The application connected to a
  REST API, loading and sending data over HTTP and handling loading states and network errors.

## Concepts Covered

- Flutter widget tree, stateless and stateful widgets
- Layout composition and responsive user interfaces
- Reusable and configurable UI components
- Navigation and routing between screens
- User input, forms and validation
- State management and separation of concerns
- Asynchronous programming with `Future` and `async` / `await`
- REST API integration, JSON serialization and error handling

## Installation

1. **Clone the repository together with all projects**

```bash
   git clone --recurse-submodules https://github.com/Constantin-Stamate/mobile-applications-labs
```

2. **Navigate to the repository directory**

```bash
   cd mobile-applications-labs
```

3. **Initialize the submodules** (only if the repository was cloned without `--recurse-submodules`)

```bash
   git submodule update --init --recursive
```

4. **Navigate to the project you want to run**

```bash
   cd <project-name>
```

5. **Install the project dependencies**

```bash
   flutter pub get
```

6. **Run the application** on an emulator, a physical device or the browser

```bash
   flutter run
```

## User Guide

To explore and use the projects in this repository, follow these steps:

- Make sure the Flutter SDK is installed and configured by running `flutter doctor`.
- Choose a project from the sections above, based on the topic you want to study.
- Open its folder as a separate Flutter project in your IDE, so that its own `pubspec.yaml` is used.
- Read the project's `README.md` to understand its features and any additional setup it requires.
- Start an Android emulator, an iOS simulator or connect a physical device, then run the application.
- For the Medical Appointment track, go through the projects in order — UI, state management and
  REST API — to follow how the same application evolves from one laboratory work to the next.
- To get the latest version of every project, update all submodules at once:

```bash
   git submodule update --remote --merge
```

## Technologies Used

- Programming Language: Dart
- Framework: Flutter
- Networking: HTTP / REST API
- Platforms: Android, iOS, Web
- IDE: Android Studio / Visual Studio Code
- Version Control: Git, GitHub

## Resources

For a deeper understanding of the tools and concepts used in these projects:

- [Flutter Documentation](https://docs.flutter.dev/) — the official reference for widgets, layouts,
  navigation, state management and platform integration.

- [Dart Language Tour](https://dart.dev/language) — a complete overview of the Dart language,
  including null safety, classes, collections and asynchronous programming.

- [Flutter – State Management](https://docs.flutter.dev/data-and-backend/state-mgmt) — an
  introduction to state management in Flutter and the main approaches available.

- [Flutter – Fetch Data from the Internet](https://docs.flutter.dev/cookbook/networking/fetch-data) —
  a practical guide to sending HTTP requests and converting JSON responses into Dart objects.

- [Git Submodules – Pro Git Book](https://git-scm.com/book/en/v2/Git-Tools-Submodules) — a clear
  explanation of how submodules are cloned, updated and managed.

## Author

This repository was developed as part of the **Mobile Application Programming Course** at **UTM
(Technical University of Moldova)**.

- GitHub: [Constantin-Stamate](https://github.com/Constantin-Stamate)
- Email: constantinstamate.r@gmail.com