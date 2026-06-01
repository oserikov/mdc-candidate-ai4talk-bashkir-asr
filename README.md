Note: upon uploading on the MDC, this will not be a GitHub repository; it will be a tar.gz file.

# AI4TALK Bashkir ASR

## About the dataset
This is an adapted and reorganized Bashkir subset of AIRI's AI4TALK dataset. It is intended for automatic speech recognition: each row identifies a speech segment in an MP3 file and provides an IPA-like transcription. Audio files are stored in `audio/`, and `asr.csv` references them with relative paths. The original AI4TALK language code is `bak`; the recommended MDC locale is `ba`.

## Data schema
The main data file is `asr.csv`.

- `id`: original AI4TALK row identifier.
- `start`: segment start time in seconds.
- `end`: segment end time in seconds.
- `source`: relative path to the MP3 file under `audio/`.
- `lang`: original AI4TALK language code.
- `transcription`: IPA-like transcription of the speech segment.

## Purpose of sharing
Making unique datasets visible.

## Attribution and license
Original dataset: AI4TALK by the Artificial Intelligence Research Institute (AIRI).

Original URL: https://github.com/AIRI-Institute/AI4TALK

License: Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0), https://creativecommons.org/licenses/by-sa/4.0/

This repository is an adapted/reorganized subset prepared for inspection before MDC upload.
