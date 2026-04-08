<div id="top">

<!-- HEADER STYLE: COMPACT -->
<img src="vandanatunes.jpg" width="40%" align="left" style="margin-right: 15px">

# <code>❯ VandanaTunes</code>
<em>Local-first Flutter music player with Android-native playback, persistent library data, and automated APK releases on GitHub.</em>

<!-- BADGES -->
<em>Built with the tools and technologies:</em>

<img src="https://img.shields.io/badge/JSON-000000.svg?style=plastic&logo=JSON&logoColor=white" alt="JSON">
<img src="https://img.shields.io/badge/JetBrains-000000.svg?style=plastic&logo=JetBrains&logoColor=white" alt="JetBrains">
<img src="https://img.shields.io/badge/GitHub-181717.svg?style=plastic&logo=GitHub&logoColor=white" alt="GitHub">
<img src="https://img.shields.io/badge/Android-34A853.svg?style=plastic&logo=Android&logoColor=white" alt="Android">
<img src="https://img.shields.io/badge/Gradle-02303A.svg?style=plastic&logo=Gradle&logoColor=white" alt="Gradle">
<img src="https://img.shields.io/badge/Dart-0175C2.svg?style=plastic&logo=Dart&logoColor=white" alt="Dart">
<img src="https://img.shields.io/badge/Flutter-02569B.svg?style=plastic&logo=Flutter&logoColor=white" alt="Flutter">
<img src="https://img.shields.io/badge/Kotlin-7F52FF.svg?style=plastic&logo=Kotlin&logoColor=white" alt="Kotlin">
<img src="https://img.shields.io/badge/YAML-CB171E.svg?style=plastic&logo=YAML&logoColor=white" alt="YAML">

<br clear="left"/>

## ☀️ Table of Contents

1. [🌞 Overview](#-overview)
2. [🔥 Features](#-features)
3. [🌅 Project Structure](#-project-structure)
4. [🚀 Getting Started](#-getting-started)
    4.1. [🌟 Prerequisites](#-prerequisites)
    4.2. [⚡ Installation](#-installation)
5. [🤝 Contributing](#-contributing)
6. [📜 License](#-license)

---

## 🌞 Overview

VandanaTunes is a Flutter-based Android music player that keeps its core UX in Dart while using native Kotlin playback plumbing for media controls, audio focus, and notification handling.

The project includes:

- Android-native playback and media session integration
- Persistent local data for playlists, likes, recents, and search history
- Fixed app version `143.143.143`
- A GitHub Actions workflow that builds and publishes `VandanaTunes.apk` to the repo Releases page on every push

---

## 🔥 Features

- Search YouTube-backed music content from the app
- Play audio with native Android media controls
- Save liked songs, recents, and custom playlists locally
- Add tracks to custom playlists from the player
- Auto-build and publish `VandanaTunes.apk` to GitHub Releases via Actions

### Automated APK Release

Every push to the GitHub repository triggers:

1. `flutter pub get`
2. `flutter build apk --release`
3. Upload of `VandanaTunes.apk` to the repository Releases page under the `Pragyan` tag

Workflow file: `.github/workflows/android-release.yml`

---

## 🌅 Project Structure

```sh
lib/
├── api/
│   └── youtube_service.dart
├── providers/
│   ├── library_provider.dart
│   ├── playback_provider.dart
│   └── search_provider.dart
├── screens/
│   ├── downloads_screen.dart
│   ├── home_screen.dart
│   ├── library_screen.dart
│   ├── now_playing_screen.dart
│   ├── search_screen.dart
│   ├── settings_screen.dart
│   └── shell.dart
├── services/
│   └── native_player_service.dart
├── widgets/
│   ├── app_bottom_bar.dart
│   ├── infinite_marquee_text.dart
│   ├── mini_player.dart
│   └── playlist_sheets.dart
├── database_helper.dart
├── main.dart
└── theme.dart
```

---

## 🚀 Getting Started

### 🌟 Prerequisites

- Flutter SDK
- Android Studio or Android SDK
- A connected Android device or emulator

### ⚡ Installation

1. **Clone the repository:**

    ```sh
    git clone https://github.com/pragyanpandey2801/VandanaTunes.git
    ```

2. **Navigate to the project directory:**

    ```sh
    cd VandanaTunes
    ```

3. **Clean existing dependencies:**

    ```sh
    flutter clean
    ```

4. **Install the app dependencies:**

    ```sh
    flutter pub get
    ```

5. **Start the app or build an APK:**

    ```sh
    flutter run
    ```

    ```sh
    flutter build apk
    ```

---

## 🤝 Contributing

- **💬 [Join the Discussions](https://github.com/pragyanpandey2801/VandanaTunes/discussions)**: Share feedback, ideas, and design suggestions.
- **🐛 [Report Issues](https://github.com/pragyanpandey2801/VandanaTunes/issues)**: Submit bugs or request features for VandanaTunes.
- **💡 [Submit Pull Requests](https://github.com/pragyanpandey2801/VandanaTunes/pulls)**: Open a PR with focused, reviewable changes.

<details closed>
<summary>Contributing Guidelines</summary>

1. **Fork the Repository**: Start by forking the project repository to your GitHub account.
2. **Clone Locally**:
   ```sh
   git clone https://github.com/pragyanpandey2801/VandanaTunes.git
   ```
3. **Create a New Branch**:
   ```sh
   git checkout -b new-feature-x
   ```
4. **Make Your Changes**: Develop and test your changes locally.
5. **Commit Your Changes**:
   ```sh
   git commit -m 'Implemented new feature x.'
   ```
6. **Push to GitHub**:
   ```sh
   git push origin new-feature-x
   ```
7. **Submit a Pull Request**: Create a PR against the original project repository.
8. **Review**: Once your PR is reviewed and approved, it will be merged into the main branch.
</details>

<details closed>
<summary>Contributor Graph</summary>
<br>
<p align="left">
   <a href="https://github.com/pragyanpandey2801/VandanaTunes/graphs/contributors">
      <img src="https://contrib.rocks/image?repo=pragyanpandey2801/VandanaTunes">
   </a>
</p>
</details>

---

## 📜 License

This repository does not currently include a LICENSE file. Add one before distributing or reusing the project under explicit terms.

<div align="right">

[![][back-to-top]](#top)

</div>

[back-to-top]: https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square

---
