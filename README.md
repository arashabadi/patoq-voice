# The voice of Mirza

The sounds with which Mirza reads the book [PATOQ](https://github.com/arashabadi/patoq) aloud, in Persian and English. One folder for each lesson, one file for each part and language: `biology_fundamentals/gene-expression-fa.m4a`.

They have a repository of their own because they are large and the book should stay light. The book fetches a file from `arashabadi.github.io/patoq-voice/` only when a reader presses “Read it to me”.

Do not change a file here by hand. `tools/voice.py` in the book makes them, together with the list that says when each sentence begins. A word that is read wrongly is corrected there too, in `say.json`: [open an issue in the book](https://github.com/arashabadi/patoq/issues).

## Voices and licence

- Persian: ganji, from recordings under CC0. English: norman, from LibriVox recordings in the public domain. Both are [Piper voices](https://huggingface.co/rhasspy/piper-voices).
- The words are those of the book, under its [MIT License](https://github.com/arashabadi/patoq/blob/main/LICENSE). The four Nextflow lessons are under [CC BY-NC-SA](https://github.com/arashabadi/patoq/blob/main/book/3-nextflow/LICENSE.md), also when they are read aloud.
- The voices are made by a computer. No person says these sentences.
