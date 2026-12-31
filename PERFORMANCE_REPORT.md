# Lotus Keys v4.0.0 — Stability, Flicker Elimination & Performance Report

## 1. Root-Cause Flicker Diagnosis & Fixes
Three concrete root causes of keyboard flickering were identified and eliminated in `KeyboardView.kt`, `KeyboardLayoutManager.kt`, and `LotusInputMethodService.kt`:

1. **Suggestion Bar Height Jumps (`34dp` → `0dp` → `34dp`)**:
   - *Before*: `KeyboardView.updateSuggestions()` toggled `suggestionBar.visibility` between `View.GONE` and `View.VISIBLE` on every word boundary, changing total IME window height and forcing full Android window relayouts.
   - *Fix*: `suggestionBar` now remains **permanently `View.VISIBLE`** at a fixed `36dp` height during typing. Empty suggestion slots toggle `View.INVISIBLE` in place, and the subtle `✦ Fix` grammar pill shares the same fixed-height row.
2. **Full View Teardown on Language Switches**:
   - *Before*: Writing `settings.activeLanguageCode` fired `SharedPreferences.OnSharedPreferenceChangeListener`, which invoked `refreshKeyboardVisuals()` → `applyTheme()` → `keysContainer.removeAllViews()`.
   - *Fix*: `prefListener` ignores `KEY_ACTIVE_LANGUAGE` updates. `KeyboardView` uses a normalized structural layout signature and persistent Row 0 dual-legend `FrameLayout`s so switching `EN_IN ↔ EN_US ↔ HI_IN ↔ HINGLISH` updates key labels and micro-legends in place with **zero `removeAllViews()`** and **zero view allocations**.
3. **5-Row vs 4-Row Symbol Page Height Jump**:
   - *Before*: `LETTERS` had 4 rows while `SYMBOLS_1` and `SYMBOLS_2` had 5 rows, causing a vertical height jump and full view rebuild on every `?123 ↔ ABC` tap.
   - *Fix*: `KeyboardLayoutManager.buildSymbolRows()` now uses the exact same 4-row `[10, 9, 9, 7]` geometry as `LETTERS`, and `KeyType.SHIFT` hosts both the Shift icon/LED and symbol-toggle label (`=\<` / `?123`) inside one persistent `FrameLayout`. Switching `LETTERS ↔ SYMBOLS_1 ↔ SYMBOLS_2` now hits the in-place fast path with **zero height jump** and **zero view rebuild**.

## 2. LotusIntelligenceEngine (3-Level Hybrid Architecture)
- **Level 1 (Instant Local Path)**: Keystrokes, prefix suggestions, autocorrect, abbreviations, and emoji search run synchronously with zero AI blocking.
- **Level 2 (Async Background Intelligence)**: Single low-priority daemon thread (`LotusIntelligence-L2`) with monotonic `AtomicLong` generation tokens, duplicate-sentence coalescing, and a bounded 96-entry LRU cache. Cursor moves, language changes, field switches, and keyboard close call `invalidateContext()`, canceling pending futures and discarding stale results.
- **Level 3 (On-Device GenAI Probe)**: Detects Android AICore (`com.google.android.aicore`) and ML Kit GenAI at runtime (API 34+) and falls back transparently to the offline `WritingAssistantEngine` on unsupported devices without silent cloud routing.

## 3. Official Unicode 18.0 Emoji Library & Indexing
- Bundled `app/src/main/assets/unicode_emoji_18_0.tsv` generated from official `unicode.org/Public/emoji/latest/emoji-test.txt` (`Unicode 18.0`, `2026-04-30`): **3,963 fully-qualified emojis** across all 10 standard categories (`RECENT` + 9 content categories), merged with conversational and Indian synonyms (`happy`, `chai`, `diwali`, `namaste`, `bharat`).
- Preloaded and indexed asynchronously on a low-priority daemon thread (`LotusEmojiPreload`) in `LotusInputMethodService.onCreate()`, keeping UI startup and first-search latency low.

## 4. Automated Verification Summary (v4.0.0)
- **Unit Test Suite**: **48 / 48 passed** (`testDebugUnitTest`, 0 failures, 0 skipped), including:
  - `OverhaulStabilityAndIntelligenceTest` (7 tests: 4-row geometry parity across all 4 languages and symbol pages, `LanguageManager` state preservation & isolated Hinglish transliteration, `WritingAssistantEngine` Grammarly-style sentence correction, `LotusIntelligenceEngine` async + stale-token cancellation + sensitive-field suppression, 3,963-emoji asset load & fast search, and `UnicodeTextStyler` Modes A/B/C).
  - All prior suites (`KeyboardControllerTest`, `AutocorrectEngineTest`, `EmojiRepositoryTest`, `KeyHitTesterTest`, `MechanicalThemeAndFontTest`, `AbbreviationAndWritingTest`, `BenchmarkMetricsTest`).
- **Build & Lint Verification**: `assembleDebug`, signed `assembleRelease`, and `lintVitalRelease` all passed with exit code 0.
- **Privacy Verification**: Zero `INTERNET` permission in `AndroidManifest.xml`; sensitive/password fields bypass suggestions, learning, grammar hints, and Unicode styling.
