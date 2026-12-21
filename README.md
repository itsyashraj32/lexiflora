# Lexiflora

[Open the live garden](https://itsyashraj32.github.io/lexiflora/)

Lexiflora is an English dictionary in a 3D meadow of ASCII flowers. Search for a word to fly to its flower, or pick a bloom to discover a word. Each entry can include pronunciation, definitions, examples, synonyms, and antonyms.

## Explore the garden

| Action | Controls |
| --- | --- |
| Search | Press `/` or select the search field, type a word, and press Enter. |
| Move | Drag, scroll with two fingers, or use the arrow keys or WASD. |
| Change altitude | Press E to rise and Q to descend, or pinch on a touch screen. |
| Read a word | Select a flower. Switch between parts of speech or follow a related word. |
| Return | Select the open flower again or press Escape. |

## Use it offline

Open [index.html](https://github.com/itsyashraj32/lexiflora/blob/main/index.html), select **Download raw file**, and open the saved file in a modern browser with WebGL 2 and gzip decompression support. The file contains the garden, styles, and more than 147,000 dictionary entries. No installation or local server is required.

## Dictionary sources and privacy

- The embedded dictionary uses [Princeton WordNet 3.0](https://wordnet.princeton.edu/) and additional Lexiflora entries. American pronunciation guides are adapted from [CMUdict](https://github.com/cmusphinx/cmudict). Data licenses are available under **Dictionary sources** in the entry view.
- If a submitted term has no local definition, Lexiflora can send it to [FreeDictionaryAPI.com](https://freedictionaryapi.com/) for additional [Wiktionary](https://en.wiktionary.org/) entries, including words in other languages. These entries are attributed to Wiktionary contributors under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Online lookup requires an internet connection.
- Spoken pronunciation uses your browser’s speech synthesis service. Voice availability depends on your device.

## Publishing

GitHub Pages serves `index.html` from the root of the `main` branch. The [Three.js](https://threejs.org/) renderer and its license are bundled in the file.

Created by Yashraj.
