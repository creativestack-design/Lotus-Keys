# Changelog

## v8.2.4 (versionCode 93)
- Wired the full 110,126-word offline English dictionary into `AutocorrectEngine` and `SpellCorrectionEngine` with `(length, firstChar)` indexing and tiered frequency ranking.
- Enabled safe 3-letter high-frequency transposition/adjacent-key auto-replace and reliable auto-replace across common and deep English dictionary words.

## v8.2.3 (versionCode 92)
- Enabled equal English (110k+ words) and expanded Hinglish (~700+ words) glide typing with frequency-tiered priors.
- Fixed auto-replace in messaging and search fields that set `TYPE_TEXT_FLAG_NO_SUGGESTIONS` (e.g., Telegram, Compose) and defaulted auto-replace strength to Balanced.

## v8.2.1 (versionCode 90)
- Fixed full-screen IME height expansion via custom `keysFrame.onMeasure()` sizing `glideTrailOverlay` to exact key-grid bounds.
- Calibrated glide confidence thresholds so real-device swipes type the top word directly while displaying suggestions simultaneously.

## v8.2.0 (versionCode 89)
- Added modular offline Context-Aware Autocorrect & Smart Word Replacement pipeline (`com.lotuskeys.keyboard.correction`).

## v8.1.0 (versionCode 88)
- Upgraded modular offline Advanced Glide Typing Engine (`com.lotuskeys.keyboard.glide`).
