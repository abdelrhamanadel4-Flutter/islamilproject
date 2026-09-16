# Islamic App

A Flutter Islamic app (offline) presenting Quran, Hadith, Azkar, tasbih counter, prayer-time UI, and radio content. All content ships bundled with the app — no network connection required.

## Features

- **Intro screens** using an introduction/slideshow component
- **Quran tab**: browse all 114 surahs (bundled text), open a surah to read its verses, and search for surahs
- **Hadith tab**: browse a collection of Hadith (bundled text files) with a details view
- **Sebha (tasbih) tab**: tap-to-count tasbih counter with a rotating animation and cycling dhikr text (Subhan Allah, Alhamdulillah, Allahu Akbar, La ilaha illa Allah) plus a reset button
- **Radio tab**: Radio / Reciters toggle with a station list UI
- **Time tab**: prayer-time card, a carousel of prayer items, and Morning/Evening Azkar entry cards
- Dark theme with themed bottom navigation

> Note: prayer times and radio stations are presented as UI content in the current build; they are not yet wired to a live calculator or streaming service.

## Tech Stack

- Flutter / Dart
- `introduction_screen` — intro/slideshow
- `carousel_slider` — prayer items carousel
- `toggle_switch` — radio/reciters switch
- `flutter_svg`, `google_fonts` — assets and typography
- `flutter_native_splash` — splash screen

## Project Structure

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

## Getting Started

```bash
git clone https://github.com/abdelrhamanadel4-Flutter/islamilproject.git
cd islamilproject
flutter pub get
flutter run
```