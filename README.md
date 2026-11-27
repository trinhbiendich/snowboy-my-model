# Snowboy Custom Hotword Models

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 2.7](https://img.shields.io/badge/Python-2.7-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Snowboy](https://img.shields.io/badge/Snowboy-Hotword%20Detection-blue)](https://github.com/Kitt-AI/snowboy)

A collection of custom **Snowboy** personal hotword detection models (`.pmdl`), 16 kHz mono WAV voice samples, and a Python training script (`training.py`) for generating wake-word models via the Snowboy Training API.

## Key Features

- **17 Pre-trained Personal Models (`.pmdl`)**: Ready-to-use Snowboy wake-word models in the repository root for offline hotword and keyword detection.
- **42 Voice Training Samples (`.wav`)**: 16-bit PCM, mono, 16,000 Hz audio recordings organized in `wav/` (10 phrase sets × 3 recordings) and `traiwav/` (4 phrase sets × 3 recordings).
- **Snowboy API Training Script (`training.py`)**: Base64-encodes three WAV voice samples and sends a JSON payload to the Snowboy Training API (`https://snowboy.kitt.ai/api/v1/train/`) to download a trained `.pmdl` model.

## Tech Stack

- **Language**: Python 2.7 (`sys`, `base64`, `requests`)
- **Hotword Engine**: [KITT.AI Snowboy](https://github.com/Kitt-AI/snowboy) (`.pmdl` personal model format)
- **Audio Format**: RIFF WAVE, 16-bit PCM, mono, 16 kHz

## Project Structure

```text
snowboy-my-model/
├── training.py                                    # Snowboy Training API client script
├── *.pmdl                                         # 17 pre-trained Snowboy personal models
├── traiwav/                                       # 12 WAV training samples (4 sets × 3 recordings)
│   ├── oganic-cosmetic-0{1..3}.wav
│   ├── sinh-trac-van-tay-0{1..3}.wav
│   ├── thoat-vi-dia-dem-0{1..3}.wav
│   └── thuc-pham-amway-0{1..3}.wav
├── wav/                                           # 30 numbered WAV samples (001–010 × 3 recordings)
│   ├── 001.thuc-pham-chuc-nang-tri-ung-thu-0{1..3}.wav
│   ├── 002.ung-thu-va-an-uong-khoa-hoc-0{1..3}.wav
│   ├── 003.thuc-pham-tri-ung-thu-0{1..3}.wav
│   ├── 004.sinh-trac-van-tay-va-thuc-pham-chuc-nang-0{1..3}.wav
│   ├── 005.dieu-tri-benh-bang-thuc-pham-chuc-nang-0{1..3}.wav
│   ├── 006.my-pham-huu-co-amway-0{1..3}.wav
│   ├── 007.amway-oganic-cosmetic-0{1..3}.wav
│   ├── 008.giai-doc-to-bang-thuc-pham-chuc-nang-amway-0{1..3}.wav
│   ├── 009.tri-benh-bang-thuc-pham-chuc-nang-0{1..3}.wav
│   └── 010.chua-thoat-vi-dia-dem-bang-thuc-pham-amway-0{1..3}.wav
├── LICENSE
└── README.md
```

### Included `.pmdl` Models

| Model File | Model File |
| --- | --- |
| `amway.pmdl` | `sinh-trac-van-tay.pmdl` |
| `amwayvietnam.pmdl` | `sinh-trac-van-tay-va-thuc-pham-chuc-nang.pmdl` |
| `an-uong-khoa-hoc.pmdl` | `thoat-dia-dem.pmdl` |
| `dieu-tri-benh.pmdl` | `thuc-pham-amway.pmdl` |
| `itamway.pmdl` | `thuc-pham-chuc-nang-tri-ung thu.pmdl` |
| `my-pham-huu.pmdl` | `thuc-pham-chuc-nang-tri-ung-thu.pmdl` |
| `oganic-cosmetic.pmdl` | `thuc-pham-tri-ung-thu.pmdl` |
| `pham-chuc-nang.pmdl` | `tpcntut.pmdl` |
| `xoa-bam-huyet.pmdl` | |

## Prerequisites

- **Python 2.7** (`training.py` uses Python 2 `print` statements and byte-string file I/O)
- **`requests`** Python package:

```bash
pip install requests
```

## Getting Started & Usage

### 1. Clone the Repository

```bash
git clone https://github.com/trinhbiendich/snowboy-my-model.git
cd snowboy-my-model
```

### 2. Configure `training.py`

Before running `training.py`, update the metadata constants at the top of the file with your own Snowboy API token and recording parameters:

```python
token = "YOUR_SNOWBOY_API_TOKEN"
language = "ot"
age_group = "20_29"
gender = "M"
microphone = "macbook microphone"
```

### 3. Train a Personal Model

`training.py` accepts **5 positional arguments**: three WAV sample paths, the hotword name, and the output `.pmdl` file path:

```bash
python training.py <wav1> <wav2> <wav3> <hotword_name> <out_model_name>
```

Example using included training samples:

```bash
python training.py \
  traiwav/oganic-cosmetic-01.wav \
  traiwav/oganic-cosmetic-02.wav \
  traiwav/oganic-cosmetic-03.wav \
  oganic-cosmetic \
  oganic-cosmetic.pmdl
```

> **Note:** KITT.AI shut down the hosted `https://snowboy.kitt.ai/api/v1/train/` service at the end of 2020. The pre-trained `.pmdl` models included in this repository remain usable offline with Snowboy decoders (for example, `python demo.py amway.pmdl` from the [Snowboy](https://github.com/Kitt-AI/snowboy) repository).

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
