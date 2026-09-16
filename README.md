# Islamic App — Quran, Hadith & Azkar 🕌

A Flutter Islamic app that presents Quran, Hadith, Azkar, a tasbih counter, prayer-time UI, and radio content. All content ships bundled with the app — no network connection required.

> This repository contains the offline Islamic content mobile application.

## ✨ Overview

The app opens with an intro slideshow, then presents a five-tab home: **Quran**, **Hadith**, **Sebha**, **Radio**, and **Time**. Quran surahs and Hadith are bundled as local text files and read entirely offline; the Sebha tab provides an interactive tasbih counter; the Time tab presents a prayer-time card, a prayer carousel, and Morning/Evening Azkar entries.

## 🚀 Features

- 📖 Intro screens with an introduction/slideshow component
- 📚 **Quran tab**: all 114 surahs (bundled text), verse detail view, and surah search
- 🗒️ **Hadith tab**: a collection of Hadith (bundled text files) with a details view
- 📿 **Sebha tab**: tap-to-count tasbih counter with a rotating animation, cycling dhikr text (Subhan Allah, Alhamdulillah, Allahu Akbar, La ilaha illa Allah), and a reset button
- 📻 **Radio tab**: Radio / Reciters toggle with a station list UI
- 🕐 **Time tab**: prayer-time card, prayer items carousel, and Morning/Evening Azkar cards
- 🌙 Dark theme with themed bottom navigation

## 🛠️ Tech Stack

### Framework & Language

- Flutter
- Dart

### UI & Design

- `introduction_screen` — intro slideshow
- `carousel_slider` — prayer items carousel
- `toggle_switch` — Radio / Reciters switch
- `flutter_svg` — vector assets
- `google_fonts` — typography

### Device Services

- `flutter_native_splash` — splash screen

## 🏗️ Project Structure

```
lib/
├── UI/
│   ├── home/            # intro + home screen
│   └── tapes/           # quran, hadith, sebha, radio, time tabs
└── untiless/            # routes, colors, styles, theme, assets

assets/
├── images/              # UI images and icons
├── files/quran/         # surah text files (1..114)
└── files/Hadeeth/       # hadith text files
```

## 📱 Application Version

Current project version: **1.0.0+1**

## 📸 Screenshots

Add screenshots here to showcase the intro, Quran list, Hadith details, tasbih counter, and prayer-time screens.

## ▶️ Getting Started

```bash
git clone https://github.com/abdelrhamanadel4-Flutter/islamilproject.git
cd islamilproject
flutter pub get
flutter run
```

## 📄 Note

The app is fully offline — Quran and Hadith content are bundled in `assets/`. Prayer times and radio stations are presented as UI content in the current build and are not yet wired to a live calculator or streaming service.