# Quack Translator

Quack Translator is an experimental web page that reads Ducki Pona, the MicroDuck ducks’ tone language, and shows rough English translations. It knows the 120 words of the duck language table.

- **Listen** for the ducks’ tone words or choose a recording. The page hears and plays note patterns for all 120 words, including the 13 added on 2026-12-26. The microphone stops after 10 minutes without a recognised Ducki Pona word.
- The page always filters the sound to the ducks’ note range (450 to 3200 Hz) before decoding. There is no new control. The filter is for steady noise such as a fan, a hum or hiss. It does not filter out voices, a TV or two ducks quacking at once because those sounds share the ducks’ note range.
- Heard lines appear in the read-out box with the duck’s name. If both ducks speak on one line, both names appear in the order heard, for example `Cream, Lavender:`. The page shows `A duck:` when it cannot tell which duck spoke.
- The button cycles through **English**, **Toki Pona**, and **both**, with English below Toki Pona. The box starts in English. Captions give the word-by-word reading.
- Type or paste Ducki Pona words or note codes with `|` between words, then press Return or leave the text box. The page strips a leading duck label before reading the words and shows it with the line. Clear empties the read-out box and Captions.
  When you paste notes, put `|` between words.
- The English-to-Ducki Pona box has been removed.

Everything runs on the page itself: no server, no AI model and no account.

Each word says whether the ducks were taught it (40 words so far). Unmatched notes or words show as unknown; the page never guesses.

Audio and translations stay on your phone. Once the page is open, it processes microphone input and audio files locally and keeps translations in memory until you clear them or close the page.

## Open in Safari on iPhone

1. Open the translator’s HTTPS page in Safari. https://dolfintech.github.io/quack-translator/
2. Tap **Share**, choose **Add to Home Screen**, then tap **Add**.
3. Open Quack Translator. Tap **Start listening** and allow microphone access, or tap **Choose audio** to open a recording. The audio picker may offer recording on iOS.

Microphone access, the audio picker and Home Screen launch remain untested on an iPhone. Offline relaunch is unverified.

## Simulated recording tests, 2026-12-25

The room replay uses simulated recordings of the eight taught sound words with the full 120-word table loaded and the page’s filter on. The table pools the two duck voices. Each result gives correct, unknown and wrong counts in that order.

| Input | Takes | Web translator | Python reference |
| --- | ---: | ---: | ---: |
| Clean WAVs | 10 | 10 / 0 / 0 | 10 / 0 / 0 |
| Clean paired replay | 48 | 48 / 0 / 0 | 48 / 0 / 0 |
| Simulated room noise, 25 dB SNR | 240 | 240 / 0 / 0 | 240 / 0 / 0 |
| Simulated room noise, 12 dB SNR | 240 | 240 / 0 / 0 | 240 / 0 / 0 |
| Simulated room noise, 3 dB SNR | 240 | 240 / 0 / 0 | 1 / 232 / 7 |
