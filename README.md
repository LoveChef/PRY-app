# PRY App

En minimal Flutter-app som visar texten "PRY" i typsnittet Orbitron mot en mörk bakgrund.

## Funktioner

- En enda skärm med centrerad vit text "PRY" (Orbitron, storlek 48) på mörkgrå bakgrund (`#2E2E2E`)

## Teknik

- Flutter och Dart (SDK `>=2.17.0 <4.0.0`)
- Typsnittet Orbitron, inkluderat i `assets/fonts/`
- Codemagic för iOS-bygge (`codemagic.yaml`)

## Kom igång

Kräver Flutter SDK.

```
flutter pub get
flutter run
```

Repot innehåller bara iOS-plattformen. Ett release-bygge för iOS görs med:

```
flutter build ios --release
```

## Codemagic

`codemagic.yaml` definierar arbetsflödet `ios-build`, som körs vid varje push: det kör `flutter pub get` och `flutter build ios --release`.

## Projektstruktur

```
lib/main.dart                       Appens hela kod
assets/fonts/Orbitron-Regular.ttf   Typsnitt
ios/                                iOS-projekt
pubspec.yaml                        Beroenden och typsnitt
codemagic.yaml                      CI-konfiguration för iOS
```
