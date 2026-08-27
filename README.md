🎮 Color Voice Challenge

An offline Android game where players test their color recognition and voice interaction skills through a fun and simple challenge.

✨ Features

* 🎨 Color-based gameplay
* 🎤 Voice interaction and speech synthesis support
* 📱 Designed for Android devices
* 📴 Works completely offline
* 💾 Local game data using browser LocalStorage
* 🔊 Web Audio support
* 📳 Haptic feedback on supported devices
* ⚡ Lightweight and fast
* 🔒 No internet permission required

🎯 How to Play

1. Launch Color Voice Challenge.
2. Follow the color challenge displayed on the screen.
3. Use the available voice/game interaction.
4. Complete the challenge and improve your score.
5. Play again and try to beat your previous performance.

🛠️ Built With

* Android Studio
* Java
* HTML5
* CSS3
* JavaScript
* Android WebView
* Gradle

📂 Project Structure

ColorVoiceChallenge-Android/
├── app/
│   └── src/
│       └── main/
│           ├── assets/
│           │   └── index.html
│           ├── java/
│           ├── res/
│           └── AndroidManifest.xml
├── gradle/
│   └── wrapper/
├── build.gradle
├── settings.gradle
├── gradle.properties
└── README.md

🚀 Run the Project

Requirements

* Android Studio
* Android SDK
* Android device or Android Emulator
* USB debugging enabled when using a physical device

Steps

1. Clone or download this repository.
2. Open the project folder in Android Studio.
3. Allow Gradle to synchronize the project.
4. Connect an Android phone or start an emulator.
5. Select the app run configuration.
6. Click Run ▶.

🌐 Offline Design

The game is designed to work without an internet connection.

The main game file is located at:

app/src/main/assets/index.html

The Android application loads the game locally using:

file:///android_asset/index.html

No external internet connection is required for the core game.

🔐 Privacy

Color Voice Challenge does not require an internet permission for the game.

Game-related data can be stored locally on the device using browser LocalStorage.

📱 Android

This project packages the HTML/JavaScript game inside an Android application using WebView.

This allows the game to run as a standalone Android app while keeping the original game logic inside the local web assets.

👨‍💻 Developer

Ahsan Ali

Software Engineering Student

⸻

⭐ If you like this project, consider giving the repository a Star.

Color Voice Challenge
🎨 Play. 🎤 Speak. 🏆 Challenge yourself.
