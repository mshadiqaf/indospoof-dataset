<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="INDO-SPOOF" width="560">
  </picture>
</p>

<p align="center">
  <b>Indonesian speech corpus for voice anti-spoofing</b><br>
  Version 1.0
</p>

<p align="center">
  <img alt="Version 1.0" src="https://img.shields.io/badge/version-1.0-E5202E">
  <img alt="Language Indonesian" src="https://img.shields.io/badge/language-Indonesian-blue">
  <img alt="8,044 audio files (17.6 h)" src="https://img.shields.io/badge/audio-8%2C044%20(17.6%20h)-blue">
  <a href="https://huggingface.co/datasets/mshadiqaf/indospoof"><img alt="Hugging Face Dataset" src="https://img.shields.io/badge/Hugging%20Face-mshadiqaf%2Findospoof-FFD21E?logo=huggingface&logoColor=000"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-Non--Commercial%20Research-lightgrey"></a>
</p>

---

## Overview

INDO-SPOOF v1.0 is an Indonesian speech anti-spoofing dataset containing bona fide recordings from five anonymized native speakers paired with voice-cloned spoof speech from two synthesis systems: OmniVoice (open-weights) and ElevenLabs (commercial). Each speaker reads the same 343 Indonesian sentences, and both systems clone each speaker on the same transcripts, allowing direct comparison between real and synthesized speech on matching content and speaker identity.

We developed this dataset in the Informatics Study Program at Institut Teknologi Kalimantan (ITK), Balikpapan, Indonesia. This GitHub repository contains the directory layout, transcripts, synthesis configurations, and per-file metadata logs. The audio archive (1.6 GB, 8,044 files) is distributed under gated access on [Hugging Face (`mshadiqaf/indospoof`)](https://huggingface.co/datasets/mshadiqaf/indospoof).

## Dataset Summary

| Attribute | Details |
|---|---|
| Speakers | 5 anonymized native Indonesian speakers (3 female: `f01`, `f02`, `f03`; 2 male: `m01`, `m02`) |
| Transcripts | 343 Indonesian sentences per speaker, 3,986 words total ([`transcript_all.txt`](transcript_all.txt)) |
| Speech style | Read speech |
| Spoof generators | OmniVoice (`k2-fsa/OmniVoice`, clone mode) and ElevenLabs (`eleven_multilingual_v2`) |
| Total audio | 8,044 files, 17.62 hours (~1.6 GB) |

### Main Subset

| Subset | Files | Duration | Format |
|---|---:|---:|---|
| Bona fide (recorded) | 1,715 | 3.48 h | FLAC, 16 kHz, mono, 16-bit |
| Spoof: OmniVoice | 1,715 | 4.42 h | WAV, 24 kHz, mono, 16-bit |
| Spoof: ElevenLabs (`s0`) | 1,709 | 3.46 h | FLAC, 16 kHz, mono, 16-bit |
| **Subtotal** | **5,139** | **11.36 h** | |

Six utterances in ElevenLabs `s0` failed during synthesis (`f02-077`, `f03-135`, `f03-245`, `f03-246`, `f03-247`, `f03-256`). Their failure entries are recorded in the respective `generation_log.csv` files.

### Additional Subset: ElevenLabs Parameter Variants

These subsets vary ElevenLabs synthesis parameters (stability, similarity boost, style, speaker boost, and speaking rate) for selected speakers. All files are FLAC, 16 kHz, mono, 16-bit.

| Config | Speakers | Files | Duration |
|---|---|---:|---:|
| `s1` | `f02`, `f03` | 686 | 1.59 h |
| `s2` | `f02`, `f03` | 686 | 1.58 h |
| `s3` | `f02` (161), `f03` (343) | 504 | 1.09 h |
| `s4`, `s5`, `s6` | `f03` (343 each) | 1,029 | 1.99 h |
| **Subtotal** | | **2,905** | **6.26 h** |

Combining the main subset (5,139 files, 11.36 h) and parameter variants (2,905 files, 6.26 h) gives **8,044 files** totaling **17.62 hours**.

## Data Access and Quick Start

We exclude the audio files from Git and host them in a gated Hugging Face repository to protect speaker voice privacy under the dataset license.

1. Submit an access request at [huggingface.co/datasets/mshadiqaf/indospoof](https://huggingface.co/datasets/mshadiqaf/indospoof).
2. Once approved, sign in with `hf auth login` and load the dataset in Python:

```python
from datasets import load_dataset

ds = load_dataset("mshadiqaf/indospoof", split="train")
main_subset = ds.filter(lambda row: row["subset"] == "main")
```

To read the local transcript file in this repository (`UTF-16 LE`, format `ID: text`):

```python
with open("transcript_all.txt", encoding="utf-16") as f:
    transcripts = {
        k.strip(): v.strip()
        for line in f.read().splitlines()
        if ":" in line
        for k, v in [line.split(":", 1)]
    }
```

## Synthesis Configuration

| Parameter | OmniVoice | ElevenLabs `s0` |
|---|---|---|
| Model | `k2-fsa/OmniVoice` | `eleven_multilingual_v2` |
| Mode | Zero-shot voice clone from speaker reference | Voice clone, language code `id` |
| Settings | 32 steps, guidance 2.0, speed 1.0, denoise on | stability 0.70, similarity boost 0.85, style 0.0, speed 0.85, speaker boost on |

Full settings for `s1` to `s6`, naming rules, and log column schemas are documented in [`DATASET_STRUCTURE.md`](DATASET_STRUCTURE.md), [`omnivoice_generation_config.json`](omnivoice_generation_config.json), and each `generation_log.csv`.

## Directory Layout

Audio directories in this Git repository contain `.gitkeep` placeholders alongside metadata logs. Downloaded audio from Hugging Face mirrors the same folder paths:

```text
indospoof-dataset/
├── f01/
│   ├── bonafide/                 f01-001.flac ... f01-343.flac
│   └── spoof/
│       ├── omnivoice/            f01_001.wav ... f01_343.wav + generation_log.csv
│       └── elevenlabs/
│           └── s0/               f01-001.flac ... f01-343.flac + generation_log.csv
├── f02/                          same layout + elevenlabs/s1 ... s3/
├── f03/                          same layout + elevenlabs/s1 ... s6/
├── m01/  m02/                    same layout as f01/
├── transcript_all.txt            343 sentences, "ID: text" (UTF-16 LE)
├── omnivoice_generation_config.json
├── DATASET_STRUCTURE.md          naming conventions, audio formats, and log schemas
└── LICENSE                       INDO-SPOOF Research License v1.0 (ID / EN)
```

The three-digit number in each filename corresponds to the sentence ID in `transcript_all.txt` (for example, `f03-005.flac` and `f03_005.wav` both contain sentence `005` for speaker `f03`).

## Recommended Evaluation Practices

All five speakers read the same 343 sentences, so partition training, validation, and test sets by speaker (speaker-disjoint) to avoid speaker and text overlap across splits.

OmniVoice recordings keep their native 24 kHz sample rate, whereas bona fide and ElevenLabs recordings are 16 kHz. Resample OmniVoice to 16 kHz before mixed training or evaluation so models cannot rely on sample-rate cues.

## Copyright, License, and Ethical Use

Copyright (c) 2026 INDO-SPOOF Creator Team, Institut Teknologi Kalimantan. Copyright registration with the Directorate General of Intellectual Property (DJKI), Indonesia, is currently in progress through LPPM ITK.

Use of this dataset is governed by the [INDO-SPOOF Research License v1.0](LICENSE) (provided in Indonesian and English):

| Component | Terms |
|---|---|
| Metadata (transcripts, logs, configs, docs) | CC BY 4.0: free to use, copy, and adapt with citation |
| Audio files | Gated access; strictly for non-commercial research and education |

Key restrictions for the audio files:

1. Do not clone, imitate, or recreate the speakers' voices outside spoofing-detection experiments whose outputs are not distributed.
2. Do not attempt to identify or contact any speaker.
3. Do not redistribute the audio files, in whole or in part, without written permission from the Creator Team. Derived artifacts such as acoustic features, scores, and trained models may be published.

## Citation

```bibtex
@misc{indospoof2026,
  title        = {INDO-SPOOF v1.0: Indonesian Speech Database for Voice Anti-Spoofing},
  version      = {1.0},
  author       = {Al Fatiy, Muhammad Shadiq and Prihasto, Bima},
  year         = {2026},
  institution  = {Institut Teknologi Kalimantan},
  howpublished = {\url{https://github.com/mshadiqaf/indospoof-dataset}}
}
```

## Version History

| Version | Date | Summary |
|---|---|---|
| 1.0 | 4 November 2026 | Initial release: bona fide, OmniVoice spoof, and ElevenLabs spoof (`s0`-`s6`) across five Indonesian speakers |

## Creators and Contact

| Role | Contributor |
|---|---|
| Lead creator and dataset curation | Muhammad Shadiq Al Fatiy |
| Research supervisor | Bima Prihasto, S.Si., M.Si., Ph.D. |
| Voice contributors | Five anonymized native speakers (`f01`, `f02`, `f03`, `m01`, `m02`) |

Informatics Study Program, Department of Electrical Engineering, Informatics, and Business, Faculty of Science and Information Technology, Institut Teknologi Kalimantan, Balikpapan, Indonesia.

For audio access, submit a request through [Hugging Face](https://huggingface.co/datasets/mshadiqaf/indospoof). For metadata or documentation questions, open an issue in this repository.
