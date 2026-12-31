# Koehen Master

Record 3 seconds and change your voice — a browser-only voice filter toy.

**▶ Try it: https://kurimob-cmd.github.io/VoiceChanger/**

## Features

- Record up to 3 seconds from your microphone (auto-stops)
- 10 filters: Normal / Robot / Alien / Chipmunk / Demon / Phone / Radio / Echo / Reverse / Underwater
- Tap a filter to hear your voice with it
- Share a voice link: your recorded voice itself is embedded in the URL (a voice-specific vocoder squeezes 3 seconds into ~700 characters), ready to copy or share on X. Opening the link autoplays the voice (or plays it on first tap if the browser blocks sound)
- Share a filter link (`?f=robot` preselects the filter, so friends can record with the same one)
- No microphone? Pick an existing audio file and filter that instead
- Built-in sample voice if you have no microphone handy
- Japanese / English toggle

## Privacy

Your voice is processed only on your device. Nothing is sent to any server.

Browser only, no sign-up, free.

## Tech

A single `index.html`. Web Audio API for filters, MediaRecorder for recording. Voice links use an LPC vocoder to compress the voice into a URL parameter.

## More apps by the author

- [KanjiMaster](https://kurimob-cmd.github.io/KanjiMaster/) — kanji game with spaced repetition
- [CalcMaster](https://kurimob-cmd.github.io/CalcMaster/) — arithmetic game
- [MedicalExpenseLedger](https://kurimob-cmd.github.io/MedicalExpenseLedger/) — medical expense aggregation
- [FleaMarketLedger](https://kurimob-cmd.github.io/FleaMarketLedger/) — flea-market profit calculator
- [PocketPet](https://kurimob-cmd.github.io/PocketPet/) — virtual pet with QR-code visits and breeding
- [Cooking Process Timer](https://kurimob-cmd.github.io/Timer/) — per-step heat notes and timers

note: https://note.com/lucid_heron654 / Zenn: https://zenn.dev/kuri_cmd / X: https://x.com/NipponTimePrtcl
- When a new version is available, an update notice appears at the bottom of the page. Tap "Update" to switch to the latest version.
