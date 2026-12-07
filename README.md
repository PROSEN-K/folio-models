# Folio models

Model files downloaded on demand by the Folio desktop app (only when the user turns the feature on).
This repository contains no application code, only third-party open models and their licences.
Each file is checked against a SHA-256 checksum by the app.

| Release | Files | Model | Licence |
| --- | --- | --- | --- |
| `models-clip-v1` | `vision.onnx`, `text.onnx`, `bpe_simple_vocab_16e6.txt.gz`, `manifest.json` | OpenCLIP ViT-B-32 `datacomp_xl_s13b_b90k` (Smart Search), fp16 ONNX; OpenAI CLIP BPE vocabulary | MIT (https://github.com/mlfoundations/open_clip/blob/main/LICENSE, https://github.com/openai/CLIP/blob/main/LICENSE) |
| `models-esrgan-v1` | `RealESRGAN_x2plus.onnx`, `manifest.json`, `LICENSE-Real-ESRGAN.txt` | Real-ESRGAN x2plus (Enhance 2x), ONNX | BSD-3-Clause, Copyright (c) 2021 Xintao Wang (https://github.com/xinntao/Real-ESRGAN/blob/master/LICENSE) |
| `models-migan-v1` | `migan_pipeline_v2.onnx`, `LICENSE-MI-GAN-weights.txt` | MI-GAN 512 Places2 pipeline (Remove object), mirrored unchanged from the official pre-converted ONNX | MIT, Copyright (c) 2024 Picsart AI Research (https://github.com/Picsart-AI-Research/MI-GAN) |

The ONNX files were converted from the official weights without retraining. See each release's notes and
`manifest.json` for checksums and provenance.
