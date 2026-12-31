# Lotus Keys v3.0.0 Manual Testing Checklist

## 1. Custom Emoji Removal Verification
- [ ] Emoji picker shows exactly 10 standard tabs (Recent, Smileys, People, Animals, Food, Travel, Activities, Objects, Symbols, Flags) with zero Custom Emoji tabs or buttons.
- [ ] Settings and Onboarding contain zero references to Custom Emoji Studio or Emoji Kitchen.

## 2. Text Workshop & Free Writing Assistant
- [ ] Open Tools → **✎ Text Workshop & AI**.
- [ ] Verify Case operations (UPPERCASE, lowercase, Title Case, Sentence case, Capitalize Each Word, iNVERT cASE) show Before/After preview and only modify text on **Apply**.
- [ ] Verify Cleanup (Remove Extra Spaces, Trim, Remove Blank Lines, Normalize Line Breaks, Clean Punctuation) and Format (Bullet, Numbered, Sort A→Z, Reverse, Prefix, Suffix, Deduplicate).
- [ ] Tap **↶ Undo** after Apply and verify original text is restored.
- [ ] Run **Proofread** and all 8 **Paraphrase** modes (Natural, Professional, Friendly, Formal, Concise, Clearer, Confident, Academic); confirm names, dates, numbers, and URLs remain intact.
- [ ] Confirm Text Workshop is blocked in password fields.

## 3. Smart Abbreviations
- [ ] Type `/thanks` in a chat field → tap `⚡ Thank you for your help…` in suggestion bar → verify clean replacement.
- [ ] Type `/followup` → tap suggestion → fill `{name}`, `{document}`, `{date}` in inline editor → verify Insert stays disabled until all placeholders are filled.
- [ ] Type `https://example.com/addr` and `user@domain.com` → verify abbreviations do NOT trigger.
- [ ] Open **Smart Abbreviations Manager** → test Create, Edit, Delete, Search, Category filter, Favorites, Trigger Prefix change, and JSON Export/Import.

## 4. Standard Emoji Library & Typing
- [ ] Search `happy`, `flower`, `love`, `music`, `family` in Emoji search.
- [ ] Long-press a person/hand emoji to verify Fitzpatrick skin-tone popup; verify ZWJ family/profession sequences insert intact.
- [ ] Verify rapid typing, Backspace autocorrect Undo, Hindi predictions, Light/Dark themes, Music Player, and Voice Typing.

## Mechanical Theme Collection (13 Themes) & Custom Font Studio (v3.2.0)

- [ ] Open **Settings → Mechanical Theme Gallery (13 Themes)** and verify all 13 mechanical themes render distinct sculpted previews: Midnight Lotus, Blossom Mechanical, Obsidian, Frost, Emerald, Amethyst, Crimson, Champagne, Arctic Silver, Teal, Sunset Copper, Lavender Mist, Jade Pearl.
- [ ] Verify **no WASD highlighting** exists on any theme — all 26 alphabet keys share uniform visual treatment.
- [ ] Verify coordinated functional keys (Shift, Backspace, Enter, `?123`, Language, Emoji, Spacebar) remain crisp and readable across all 13 themes.
- [ ] Tap **Restore Default** in Theme Gallery and verify Midnight Lotus restores without resetting custom font or typing settings.
- [ ] Open **Settings → Custom Font Studio**, import a `.ttf` font and an `.otf` font via Android's document picker (Downloads / internal storage).
- [ ] Verify importing an invalid/corrupted file (e.g., a `.txt` renamed to `.ttf`) is rejected gracefully with a clear error dialog.
- [ ] Verify importing the same font twice detects the duplicate via SHA-256.
- [ ] Toggle **Compare Default** in the live keyboard preview and verify uppercase, lowercase, numbers, symbols, and suggestions update immediately.
- [ ] Apply a custom font, switch between themes in Theme Gallery, and confirm theme switching never resets the active font (and vice versa).
- [ ] Delete the active custom font and confirm automatic fallback to the Default Lotus Keys font.
- [ ] Verify typing speed, autocorrect, emoji picker, music player, Text Workshop, and Smart Abbreviations work without lag while a custom font is active.
