# MDC Technical Datasheet: AI4TALK Bashkir ASR

## Overview
A Bashkir segment-level automatic speech recognition subset of AIRI AI4TALK. It contains MP3 audio files and a CSV with time-aligned segments and IPA-like transcriptions.

## Source and provenance
- Original dataset: AI4TALK.
- Creator/licensor: Artificial Intelligence Research Institute (AIRI).
- Original URL: https://github.com/AIRI-Institute/AI4TALK.
- Original release license: Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0).
- This package is a language/task-filtered subset of the labeled AI4TALK training data.

## Task
- MDC task: ASR.
- Source language: Bashkir.
- Target language: not applicable.
- MDC locale value to use: `ba`.
- Original AI4TALK language code: `bak`.

## Contents
- Rows: 2545.
- Format: CSV, MP3.
- Columns: id, start, end, source, lang, transcription.

## CSV schema
- `id`: original AI4TALK row identifier.
- `start`: segment start time in seconds.
- `end`: segment end time in seconds.
- `source`: relative MP3 path under `audio/`.
- `lang`: original AI4TALK language code.
- `transcription`: IPA-like speech transcription.

## Audio
Audio files are MP3 files stored in `audio/`. The CSV references them as `audio/<filename>` in `source`. Audio files included: 1067.

## Intended use
Research and development for low-resource language technology.

## Known limitations
- The ASR transcription target is IPA-like phonetic text, not conventional orthography.
- The upstream AI4TALK Markdown documentation does not provide per-language source-corpus citations, consent details, speaker demographics, or recording-location metadata.
- This package is not a claim of new dataset authorship; it is an adapted redistribution under CC BY-SA 4.0.

## Omitted rows
21 rows were omitted because their `source` MP3 files were referenced but absent. Missing filenames: 6226.mp3, 6227.mp3, 6232.mp3, 6332.mp3, 6433.mp3, 7306.mp3.

## License and attribution
Redistribution and adaptation must comply with CC BY-SA 4.0. Attribute AI4TALK and AIRI, link the original repository, link the license, and mark this package as an adapted/reorganized subset.
