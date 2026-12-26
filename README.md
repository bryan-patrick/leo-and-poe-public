# Léo and Poe (currently in private beta)

![App preview](preview.jpg)

## About

Hello!

First of all, this app is not vibe coded.

Léo and Poe is the result of thousands of hours of writing code, drawing (terribly), crafting stories, rebuilding perfectly functional systems, and losing entire weekends to details no reasonable person would ever notice.

I believe craftsmanship still matters, even in a world increasingly dismissive of it. This started as a small side project to help me learn French. Somewhere along the way, a cat and a raven became an alarmingly large part of my daily life.

I love what I've made, and I hope you enjoy using it as well.

## How it works
- Read stories word by word
- Review words with flashcards
- Solve puzzles
- Collect stamps and achievements
- Nap, probably

## Built with

- [Expo](https://expo.dev/)
- [React Native](https://reactnative.dev/)
- [Expo Router](https://docs.expo.dev/router/introduction/)
- [TypeScript](https://www.typescriptlang.org/)
- [SQLite](https://www.sqlite.org/)
- [CloudKit](https://developer.apple.com/icloud/cloudkit/)

## Pronunciation notes

Text to speach has been added and it uses `fr-CA`. Also, we now have IPA pronunciations!

Settings offers **Readable pronunciation** (the default) and **IPA**. Both formats cover the complete French text shown on the card, including its article and applicable liaison or elision.

Each word stores these (in props) as `pronunciation` and `ipaPronunciation`. Update both together when adding or correcting a word.

Vowels in readable pronunciation are written like this:

- `an` / `en`: `ahn`
- `on`: `ohn`
- `in` / `ain` / `ein`: `an`
- `un`: `uhn`

The final `n` is generally there to suggest a French nasal sound. It is included often because these guides favor being approachable over exact. That's what IPA is for.

## A note about AI

### Where AI was NOT used

The entire original application including the database interface and transactions, the flashcard choice system and UI, the passage read view, the page views, and more, were created without any AI assistance or tooling whatsoever.

All of the textual and learning content is completely original.

All of the illustrations are completely original.

Original photography is used in the application (such as on the flashcard backgrounds). These are stylized version of photos that I took myself.

Squish and Affinity were used for all image optimizations, outline extrusions, and dithering effects (including on the artwork).

### Where AI IS used

Generative AI helps with translations.

Additional features have been built on top of core with AI assistance, such as the cubic bezier curve SVG component used to connect the chapters, or the extension of the flashcard system for Leo's Meowathon to give a couple examples.

AI sets up database migrations on finished chapters and word data.

Earlier versions of the app used AI generated illustrations that I used as placeholders. These have been removed and are no longer used in the project in any way.

## Where did the original repo go?

People - for whatever reason - started cloning the repo (like a lot) so I changed it to private.

## Fonts

**Lexend**: interface and the "readable" pronunciations.

**Azeret Mono**: rank/CEFR labels.

**Shadows Into Light**: handwritten headings, story titles, and decorative text.

**Noto Sans Regular**: IPA (Lexend lacks required symbols). [License](src/app/assets/fonts/NotoSans-OFL.txt).

Fonts live in `src/app/assets/fonts/`, loaded with Expo's `useFonts`.

[Adding custom fonts in React Native](https://blog.logrocket.com/how-to-add-custom-fonts-react-native/)

## Ownership and permissions

Léo and Poe is a personal, proprietary project by Bryan Patrick. All rights reserved for original project materials owned by Bryan Patrick, except where a separate license applies. Public visibility does not make these materials open source or public domain, and no public license is granted to use or reuse them. See [LICENSE](LICENSE) for the full notice and its exceptions.

Third-party materials and adaptations covered by their licenses retain those licenses, including the [dictionary-derived pronunciation data](data/french/pronunciations/README.md). The proprietary notice does not override those licenses, applicable law, GitHub's terms, or separate written agreements.

Outside contributions and pull requests are not accepted. See [CONTRIBUTING.md](CONTRIBUTING.md).

For background, see GitHub's [No License guidance](https://choosealicense.com/no-permission/).

### Copyright

IPA transcriptions are informed by the Québec French pronunciation dictionary by **Marie-Hélène Côté, Université de Lausanne**, converted to the SPPAS format and SAMPA by **Brigitte Bigi, CNRS, Laboratoire Parole et Langage**. They include editorial transcriptions for missing words, inflections, expressions, and context-dependent senses. These estimates are not presented as dictionary-verified or official pronunciations. Per-word provenance, retained dictionary source entries, copyright notices, and license terms are in [data/french/pronunciations](data/french/pronunciations/README.md).

## Preview

![App preview](simple.jpg)
