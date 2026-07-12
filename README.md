# Planet Clicker

Planet Clicker is a simple idle/clicker mobile game developed using Ionic and Angular.

The player earns energy by clicking on a planet and can purchase upgrades that increase both active clicking power and passive energy generation. The application stores the game progress locally, allowing players to continue where they left off.

As part of the project, a public NASA API was also integrated to display a daily space-related fact within the application.

## Technologies

* Ionic
* Angular
* TypeScript
* Capacitor
* Android Studio

## Features

* Click-based resource generation
* Passive income system
* Upgrade shop
* Local save system
* Game statistics
* Game reset option
* NASA API integration
* Multi-tab mobile interface
* Android platform support

## Project structure

`src/app/`
Application pages, routing and game logic.

`src/app/services/`
Services responsible for game state management and NASA API communication.

`src/assets/`
Application assets and icons.

`resources/`
Application icon and splash screen.

`android/`
Native Android project generated with Capacitor.

## Installation

Install project dependencies:

```bash
npm install
```

Run the application locally:

```bash
ionic serve
```

Synchronize the web project with the Android project:

```bash
npx cap sync android
```

The Android project can then be opened in Android Studio.

## Notes

The project was created as a mobile application development project and demonstrates the use of Ionic, Angular and Capacitor for building an Android application.

Some dependencies and APIs may have changed since the project was originally developed.
