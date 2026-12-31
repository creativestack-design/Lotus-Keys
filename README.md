<p align="center">
  <img src="docs/assets/lotus-keys-logo.png" alt="Lotus Keys App Logo" width="128" height="128" />
</p>

<h1 align="center">Lotus Keys</h1>

<p align="center">
  <strong>100% Offline, Privacy-First Native Android Keyboard (IME)</strong><br/>
  English (India) &bull; Hinglish &bull; Hindi (Devanagari) &bull; Glide Typing &bull; Context-Aware Autocorrect
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-8.2.4-E91E63?style=flat-square" alt="Version 8.2.4" />
  <img src="https://img.shields.io/badge/Android-API%2024%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android API 24+" />
  <img src="https://img.shields.io/badge/Kotlin-Native%20Views-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Internet%20Permission-ZERO-2E7D32?style=flat-square" alt="Zero Internet Permission" />
  <img src="https://img.shields.io/badge/Unit%20Tests-135%20Passing-1976D2?style=flat-square" alt="135 Tests Passing" />
  <img src="https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square" alt="MIT License" />
</p>

---

**Lotus Keys** (`com.lotuskeys.keyboard`) is a fast, 100% offline native Android IME keyboard built with Kotlin, Gradle Kotlin DSL, and native Android Views. It requires **zero** `android.permission.INTERNET` permission and runs all glide decoding, autocorrection, predictions, and visual customization strictly on-device.

## Highlights (v8.2.4)

- **Glide Typing (English + Hinglish)**: Real-time multi-signal spatial + language-model beam decoder combining a bundled **110,126-word** offline English dictionary (`english_full_dictionary.txt.gz`) and an expanded **700+ word** conversational Hinglish lexicon with equal frequency-tiered priors. Commits the top prediction directly while showing ranked alternatives in the suggestion bar for 1-tap replacement or Backspace undo.
- **Context-Aware Autocorrect & Smart Word Replacement**: Modular offline correction pipeline (`SpellCorrectionEngine`, `ContextualCorrectionEngine`, `GrammarCorrectionEngine`, `ProtectedTextDetector`, `LanguageIdentifier`, `SafeTextReplacementController`) covering all 110k+ English words, 12+ real-word confusion families, grammar rules, Hinglish protection, Devanagari matra/nukta spell fixes, and atomic Undo.
- **25 Indian-Inspired Lotus Spacebar Designs**: Reusable `SpacebarDesign` system (`00`–`24`) with 6 `SpacebarVisualStyle` modes, 5-slot color editing, Light/Dark contrast parity, and Custom Keyboard Studio.
- **Built-In Productivity Panels**: Floating top Music Player controller, Unicode 18.0 Emoji Panel, Offline Clipboard History, Smart Abbreviations with placeholder fill, Custom Fonts, and 5-row tablet layouts.
- **Two Clean Language Modes**: `English (India)` (with integrated Hinglish support) and `Hindi` (Devanagari).

## Architecture

```text
app/src/main/
├── java/com/lotuskeys/keyboard/
│   ├── clipboard/    # Offline SQLite clipboard history & capture controller
│   ├── correction/   # Context-aware autocorrect, spell, grammar & safe replacement
│   ├── designer/     # Custom Keyboard Studio, spacebar designs & mechanical drawables
│   ├── emoji/        # Offline Unicode 18.0 emoji repository & panel
│   ├── fonts/        # Offline Unicode text styler & custom font repository
│   ├── glide/        # Touch capture, path processor, beam decoder & language model
│   ├── keyboard/     # KeyboardView, KeyboardController, AutocorrectEngine & layouts
│   ├── language/     # Hinglish intelligence & language layout state manager
│   ├── media/        # Local MediaSession music player controller
│   ├── service/      # LotusInputMethodService & KeyboardSessionManager
│   └── settings/     # KeyboardSettings, SettingsActivity & OnboardingActivity
└── resources/
    └── english_full_dictionary.txt.gz  # 110,126-word offline English dictionary
```

## Build & Test

Requires **JDK 17** and **Android SDK 34** (`buildToolsVersion = "34.0.0"`).

```bash
# Run all 135 unit tests across 22 suites
./gradlew testDebugUnitTest

# Build debug APK
./gradlew assembleDebug

# Build release APK & run release lint
./gradlew assembleRelease lintVitalRelease
```

### Signed Release Builds

Provide your signing keystore via environment variables (never commit `.jks` files):

```bash
export LOTUSKEYS_STORE_FILE=/path/to/lotuskeys-release.jks
export LOTUSKEYS_STORE_PASSWORD=your_store_password
export LOTUSKEYS_KEY_ALIAS=lotuskeys
export LOTUSKEYS_KEY_PASSWORD=your_key_password
./gradlew assembleRelease
```

## Privacy Guarantee

- **Zero network access**: `android.permission.INTERNET` is absent from the merged release manifest.
- **Zero telemetry or cloud sync**: All dictionaries, personal learning, clipboard history, and preferences remain strictly on-device.
- **Sensitive-field protection**: Passwords, OTPs, emails, URLs, and `IME_FLAG_NO_PERSONALIZED_LEARNING` fields automatically disable learning and auto-replace.

See [PRIVACY.md](PRIVACY.md) for details.

## License

Released under the [MIT License](LICENSE).
