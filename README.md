# Quack Translator

Quack Translator is an experimental web page that reads Ducki Pona, the MicroDuck ducks’ tone language, and shows rough English translations. It knows the 120 words of the duck language table.

- **Listen** for the ducks’ tone words or choose a recording. The page hears the 107 words with note patterns. The microphone stops after 10 minutes without a recognised Ducki Pona word.
- Heard lines appear in the read-out box with the duck’s name. If both ducks speak on one line, both names appear in the order heard, for example `Cream, Lavender:`. The page shows `A duck:` when it cannot tell which duck spoke.
- The button cycles through **English**, **Toki Pona**, and **both**, with English below Toki Pona. The box starts in English. Captions give the word-by-word reading.
- Type or paste Ducki Pona words or note codes with `|` between words, then press Return or leave the text box. The page strips a leading duck label before reading the words and shows it with the line. Clear empties the read-out box and Captions.
- The English-to-Ducki Pona box has been removed.

Everything runs on the page itself: no server, no AI model and no account.

Each word says whether the ducks were taught it (40 words so far). Unmatched notes or words show as unknown; the page never guesses.

Audio and translations stay on your phone. Once the page is open, it processes microphone input and audio files locally and keeps translations in memory until you clear them or close the page.

## Open in Safari on iPhone

1. Open the translator’s HTTPS page in Safari. https://dolfintech.github.io/quack-translator/
2. Tap **Share**, choose **Add to Home Screen**, then tap **Add**.
3. Open Quack Translator. Tap **Start listening** and allow microphone access, or tap **Choose audio** to open a recording. The audio picker may offer recording on iOS.

Microphone access, the audio picker and Home Screen launch remain untested on an iPhone. Offline relaunch is unverified.

## Simulated recording tests

All tests used simulated recordings of the eight taught sound words, with the full 120-word table loaded. The table pools the two duck voices. Each result gives correct, unknown and wrong counts in that order. The one wrong take at 3 dB is a *wile* heard as *sin*.

| Input | Takes | Web translator | Python reference |
| --- | ---: | ---: | ---: |
| Clean WAVs | 10 | 10 / 0 / 0 | 10 / 0 / 0 |
| Clean paired replay | 48 | 48 / 0 / 0 | 48 / 0 / 0 |
| Simulated room noise, 25 dB SNR | 240 | 240 / 0 / 0 | 240 / 0 / 0 |
| Simulated room noise, 12 dB SNR | 240 | 240 / 0 / 0 | 240 / 0 / 0 |
| Simulated room noise, 3 dB SNR | 240 | 221 / 18 / 1 | 1 / 232 / 7 |
