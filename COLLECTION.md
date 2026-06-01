# Bashkir ASR Data

## Source and collection
The source dataset is AI4TALK, the AI Journey 2022 track prepared by AIRI for processing speech and text in languages spoken in Russia. This reorganized folder was derived from the labeled training split only.

## Attribution and license
- Original dataset: AI4TALK, released by the Artificial Intelligence Research Institute (AIRI).
- Original URL: https://github.com/AIRI-Institute/AI4TALK
- License: Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0).
- License URL: https://creativecommons.org/licenses/by-sa/4.0/
- This folder is an adapted/reorganized subset of the original AI4TALK training data. The changes are task/language filtering, CSV splitting, and copying referenced audio files into this language folder.

- Original source folder: `training_data/`
- Language code: `bak`
- Language: Bashkir
- Row filter used for this folder: `lang == "bak"`
- Rows included: 2566
- Unique referenced audio filenames: 1073
- MP3 files copied into this folder: 1067

## Contents
- `asr.csv`: filtered speech-recognition segment annotations.
- `*.mp3`: copied audio files referenced by `asr.csv`, when present in `training_data/`.

## CSV columns
- `id`: original row identifier from `training_data/asr.csv`.
- `start`: segment start time in the MP3 file.
- `end`: segment end time in the MP3 file.
- `source`: MP3 filename for the audio containing the segment.
- `lang`: speech language code.
- `transcription`: IPA-like transcription for the segment.

## Missing audio files
These filenames are referenced by `asr.csv` but were not present in `training_data/` at split time:

- `6226.mp3`
- `6227.mp3`
- `6232.mp3`
- `6332.mp3`
- `6433.mp3`
- `7306.mp3`

The rows referencing these files were kept so the CSV remains a complete language-filtered extract of the original annotations.
