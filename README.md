# Mandarin words

A small phone-friendly app for learning HSK 1 vocabulary lesson by lesson.

- All 15 lessons of HSK Standard Course 1, plus numbers 0 to 10, with characters, pinyin and English.
- Add your own words to any lesson or to "My words". As you type characters, pinyin (with or without tones, like `kafei`, `ka1fei1` or `kāfēi`) or English, the **Add word** tab suggests matches from a 44,000-word dictionary; pick one to fill in all three fields.
- Practise with flashcards and four quiz types, filtered by lesson.
- Tracks which words are new, being learned, learned, and due for review.
- Tap a word to hear it in Mandarin, using your device's Chinese voice.
- Play the textbook's 86 audio tracks, lesson by lesson, from the **Audio** tab. They stream from the publisher's site (Beijing Language and Culture University Press).

The lesson lists follow HSK Standard Course 1 and were checked against two lesson-by-lesson word lists.

## Using it as a website

Everything is in `index.html`. It needs no build step and no server code.

Your own words and progress are saved in the browser you use, on that device. Clearing that site's data in the browser removes them, so use **Backup** on the home page now and then. **Copy backup** or **Save as file** gives you a backup, and **Restore** loads one into another browser or device.

On Android, open the site in Chrome and choose **Add to Home screen** to use it like an app. It also works offline after the first visit.

If a word doesn't play, check that a Chinese voice is installed in your phone's text-to-speech settings.

## Hosting with GitHub Pages

1. Make the repository public (Settings, General, Danger zone, Change visibility).
2. In Settings, Pages, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. After a minute the app is at `https://<your-user-name>.github.io/mandarin-words/`.

## Dictionary

`dict.json` holds the word suggestions: one `[characters, pinyin, English, HSK level]` record per line, most common words first. It is built from:

- [CC-CEDICT](https://cc-cedict.org/wiki/) by MDBG and its contributors, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The entries were trimmed and lightly edited (variant and surname entries dropped, meanings shortened, pinyin written with tone marks). `dict.json` is shared under the same CC BY-SA 4.0 license.
- HSK levels from [complete-hsk-vocabulary](https://github.com/drkameleon/complete-hsk-vocabulary) (MIT License). Level 7 means HSK 7 to 9.
- Word frequencies for ordering from [jieba](https://github.com/fxsjy/jieba) (MIT License).

The browser downloads it the first time you open **Add word**, and keeps it for offline use after that.
