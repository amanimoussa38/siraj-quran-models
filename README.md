# Siraj Al-Quran — Warsh Whisper GGML Models

Quantized `whisper.cpp` (GGML `q5_0`) models fine-tuned specifically on **Warsh 'an Nafi'** Quran recitation, converted from Apache-2.0 Hugging Face checkpoints for the **Siraj Al-Quran (سراج القرآن)** Android app.

## Files in `models/`

| File | Source Model | Size | SHA-256 |
| --- | --- | --- | --- |
| `models/ggml-warsh-base-q5_0.bin` | `benhadjermed/tahkik-basic-warsh` | 52.7 MB (`55,295,450` B) | `1e4d2a71da5af10c74f1993b6bdcc92e49b76c75ea0ada21d1b4cb94c5ec4cbf` |
| `models/ggml-warsh-small-q5_0.bin.part0` + `.part1` | `benhadjermed/tahkik-small-warsh` | 167.1 MB (`175,209,680` B combined) | `687fb69fe8a7c5b115f43d8cafdc55b62f50a1d927e3ec786d36c4aed99ea6b1` |

To reassemble `small` manually:
```bash
cat models/ggml-warsh-small-q5_0.bin.part0 models/ggml-warsh-small-q5_0.bin.part1 > ggml-warsh-small-q5_0.bin
```
The **Siraj Al-Quran** app downloads and concatenates both parts automatically inside the app.

## Conversion Notes
- Set `max_length = 448` (matching `max_target_positions`) before running `whisper.cpp/models/convert-h5-to-ggml.py`.
- Quantized with `whisper-quantize` (`q5_0`).
- Verified loading & inference in `whisper-cli` (`load time: 95 ms` base / `174 ms` small).

## License & Attribution
- Original checkpoints by `benhadjermed` (`apache-2.0`), fine-tuned on `benhadjermed/warsh_quran_aligned`.
- `tahkik-basic-warsh` is fine-tuned from `tarteel-ai/whisper-base-ar-quran` (`apache-2.0`).
- `tahkik-small-warsh` is fine-tuned from `openai/whisper-small` (`MIT`).
