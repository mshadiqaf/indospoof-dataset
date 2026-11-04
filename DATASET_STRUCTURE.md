# INDO-SPOOF v1.0 Structure and Conventions

Technical reference for directory layout, file naming, audio formats, synthesis configurations, and metadata schemas. For a high-level overview and data access instructions, see [README.md](README.md).

## 1. Directory Layout

```text
indospoof-dataset/
├── <speaker>/                    f01, f02, f03, m01, m02
│   ├── bonafide/                 bona fide recordings
│   └── spoof/
│       ├── omnivoice/            OmniVoice spoof + generation_log.csv
│       └── elevenlabs/
│           ├── s0/               primary ElevenLabs configuration + generation_log.csv
│           └── s1 ... s6/        parameter variants for f02 (s1-s3) and f03 (s1-s6)
├── transcript_all.txt
├── omnivoice_generation_config.json
├── README.md
├── DATASET_STRUCTURE.md
└── LICENSE
```

## 2. File Naming

| Directory | Pattern | Example |
|---|---|---|
| `bonafide/` | `<speaker>-<ID>.flac` | `f01-001.flac` |
| `spoof/elevenlabs/sN/` | `<speaker>-<ID>.flac` | `f01-001.flac` |
| `spoof/omnivoice/` | `<speaker>_<ID>.wav` | `f01_001.wav` |

- `<speaker>`: lowercase speaker code (`f` = female, `m` = male).
- `<ID>`: three-digit sentence number, `001` through `343`, matching `transcript_all.txt`.

## 3. Audio Specifications

| Subset | Format | Sample rate | Channels | Bit depth |
|---|---|---|---|---|
| Bona fide | FLAC | 16 kHz | Mono | 16-bit |
| ElevenLabs (`s0`-`s6`) | FLAC | 16 kHz | Mono | 16-bit |
| OmniVoice | WAV | 24 kHz | Mono | 16-bit |

OmniVoice files retain their native 24 kHz output rate. When training or evaluating across subsets, resample OmniVoice recordings to 16 kHz so models do not separate classes based on sample-rate differences.

## 4. ElevenLabs Configurations

All configurations use model `eleven_multilingual_v2` with language code `id`.

| Config | Stability | Similarity boost | Style | Speed | Speaker boost | Speakers (successful files) |
|---|---:|---:|---:|---:|---|---|
| `s0` (primary) | 0.70 | 0.85 | 0.00 | 0.85 | Yes | `f01` (343), `f02` (342), `f03` (338), `m01` (343), `m02` (343) |
| `s1` | 0.50 | 0.30 | 0.80 | 0.70 (`f02`) / 0.85 (`f03`) | No | `f02` (343), `f03` (343) |
| `s2` | 0.50 | 0.30 | 0.80 | 0.70 (`f02`) / 0.85 (`f03`) | Yes | `f02` (343), `f03` (343) |
| `s3` | 0.50 | 0.90 | 0.80 | 0.70 (`f02`) / 0.85 (`f03`) | No | `f02` (161), `f03` (343) |
| `s4` | 0.50 | 0.90 | 0.80 | 0.85 | Yes | `f03` (343) |
| `s5` | 0.30 | 0.75 | 0.80 | 0.85 | Yes | `f03` (343) |
| `s6` | 0.75 | 0.75 | 0.80 | 0.85 | Yes | `f03` (343) |

Notes on missing files:

- Six `s0` syntheses failed (`status = failed` in `generation_log.csv`): `f02-077`, `f03-135`, `f03-245`, `f03-246`, `f03-247`, and `f03-256`.
- In `f02/spoof/elevenlabs/s3/`, sentences `001` through `161` succeeded and `162` through `343` are logged as `failed`.

## 5. Metadata Schemas

### `transcript_all.txt`

343 lines in `ID: text` format, encoded as `UTF-16 LE` with CRLF line endings.

### `spoof/elevenlabs/sN/generation_log.csv`

One row per sentence (`UTF-8` with BOM):

`timestamp`, `utterance_id`, `filename`, `status`, `error`, `latency_seconds`, `text`, `char_count`, `word_count`, `duration_seconds`, `file_size_bytes`, `sample_rate`, `channels`, `bit_depth`, `voice_id`, `model_id`, `language_code`, `stability`, `similarity_boost`, `style`, `speed`, `use_speaker_boost`

The `voice_id` column is intentionally left blank in public metadata.

### `spoof/omnivoice/generation_log.csv`

One row per sentence (`UTF-8`):

`timestamp`, `actor_id`, `utt_id`, `mode`, `filename`, `status`, `error`, `latency_seconds`, `duration_seconds`, `sample_rate`, `char_count`, `text_raw`, `text_normalized`

### `omnivoice_generation_config.json`

Records the OmniVoice model identifier, hyperparameters, text normalization settings, and per-speaker reference audio (`<speaker>-001.flac`) used for voice cloning.
