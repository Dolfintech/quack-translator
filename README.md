# Quack Translator

Quack Translator is an experimental web page that turns Ducki Pona, the MicroDuck ducks’ tone language, into English, and simple English back into Ducki Pona. It knows the 120 words of the duck language table.

- **Listen** for the ducks’ tone words, or open a recording. It hears the 107 words that have note patterns; 8 of these patterns have been taught to the ducks so far.
- **Read a duck’s line**: type or paste written words (`mi wile e telo.`) or note codes with `|` between words (`0s 1s | 0l 3s 0l 3s`). While listening or reading a recording, heard words are written into this box too, one heard line per line (an unmatched quack as “quack”).
- Each line gets a rough **English sentence**, built on the page from a small grammar (who does what, “not”, questions, places, “want to”, “can”), plus the word-by-word caption and every word’s meaning below it. It is a rough reading, not a full translation.
- **English to Ducki Pona**: type a short, simple English sentence to get a duck line, with what that line reads back as. Ducki Pona has 120 words, so many English words become a nearby word (dog and cat are both “animal”), English words it has no word for stay in [brackets] and are listed, and tense is kept only as “before” or “later”. **Read it as a duck’s line** puts the result into the box above.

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
