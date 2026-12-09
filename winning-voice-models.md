# Winning Voice Models

A running tracker of the best open-source speech-to-text (STT) and text-to-speech (TTS) models, with parameter counts, estimated memory use, licenses and, for STT, average word error rate (WER). It was seeded on 2026-12-09 from that morning's open-source voice-model digest. STT rows are sorted by average WER on the [Open ASR Leaderboard](https://paperswithcode.co/benchmark/open-asr-leaderboard), lowest first. Memory figures marked "est." are computed from parameter counts, not measured. Published figures name their source in [Sources and notes](#sources-and-notes).

**Last updated: 2026-12-09**

**Legend**
- ✅ **Commercial-friendly**: the code and the weights are both under permissive licenses (MIT, Apache-2.0, BSD, CC-BY-4.0, or the permissive OpenMDW-1.1).
- ⚠️ **Restricted**: non-commercial (CC-BY-NC), research-only, revenue-capped, GPL/copyleft, a custom license with extra conditions, or unclear licensing. Read the linked license before commercial use.

## Speech-to-text (STT)

| Model | Get it | Params | Est. RAM | WER (avg) | License | Commercial |
| --- | --- | --- | --- | --- | --- | --- |
| Cohere Transcribe 2 | [HF CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | 2.15B (BF16) | ~5.4 GB est. (BF16 + 25%) | 4.39 | Apache-2.0 | ✅ |
| Cohere Transcribe 2 Nano | [HF CohereLabs/cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) | 456M (BF16) | ~1.1 GB est. (BF16 + 25%) | n/a on leaderboard (Cohere reports 5.22 on 7 public sets / 5.77 on all 9)¹ | Apache-2.0 | ✅ |
| NVIDIA Nemotron 3.5 Transcribe | [HF nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B) | 33.7B total MoE, ~4.3B active² | 1× H100 80 GB serving target (model card); 67.5 GB BF16 weights file | 6.13 | OpenMDW-1.1 (card: "ready for commercial or non-commercial use") | ✅ |
| Qwen3-ASR 1.7B | [GitHub QwenLM/Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR) · [HF Qwen/Qwen3-ASR-1.7B](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) | 2.35B in checkpoint (named 1.7B)³ | ~5.9 GB est. (BF16 + 25%) | 6.15 | Apache-2.0 | ✅ |
| NVIDIA Parakeet-TDT-0.6B-v3 | [HF nvidia/parakeet-tdt-0.6b-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) · [GitHub NVIDIA-NeMo/Speech](https://github.com/NVIDIA-NeMo/Speech) | 627M (FP32) | ~3.1 GB est. (FP32 + 25%) | 6.95 | CC-BY-4.0 | ✅ |
| OpenAI Whisper large-v3 | [GitHub openai/whisper](https://github.com/openai/whisper) · [HF openai/whisper-large-v3](https://huggingface.co/openai/whisper-large-v3) | 1.55B (FP16) | ~10 GB VRAM (published, Whisper README "large") | 8.24 | MIT (code); Apache-2.0 (HF weights card) | ✅ |
| Fun-ASR-Nano-2512 (FunASR)⁴ | [HF FunAudioLLM/Fun-ASR-Nano-2512](https://huggingface.co/FunAudioLLM/Fun-ASR-Nano-2512) · [GitHub modelscope/FunASR](https://github.com/modelscope/FunASR) | 800M (card); 985M in checkpoint incl. audio encoder | ~2.5 GB est. (BF16 checkpoint + 25%) | 8.54 | Apache-2.0 (HF card) | ✅ |
| VibeVoice-ASR 7B | [GitHub microsoft/VibeVoice](https://github.com/microsoft/VibeVoice) · [HF microsoft/VibeVoice-ASR](https://huggingface.co/microsoft/VibeVoice-ASR) | 8.67B (BF16) | ~21.7 GB est. (BF16 + 25%); BitNet CPU build is 1.58 GB (published) | 9.54 | MIT, but README says research and development only | ⚠️ |
| SenseVoice-Small | [GitHub QwenAudio/SenseVoice](https://github.com/QwenAudio/SenseVoice) · [HF FunAudioLLM/SenseVoiceSmall](https://huggingface.co/FunAudioLLM/SenseVoiceSmall) | 234M (FP32) | ~1.2 GB est. (FP32 + 25%) | n/a | Code MIT; weights FunASR Model License v1.1⁵ | ⚠️ |

## Text-to-speech (TTS)

| Model | Get it | Params | Est. RAM | License | Commercial | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Kyutai Pocket TTS | [GitHub kyutai-labs/pocket-tts](https://github.com/kyutai-labs/pocket-tts) | 100M | 450 MB runtime (published benchmark); 234 MB with int8 | Code MIT; weights CC-BY-4.0 | ✅ | CPU, 2 cores, streaming, cloning, 7 languages |
| MOSS-TTS-Nano | [GitHub OpenMOSS/MOSS-TTS-Nano](https://github.com/OpenMOSS/MOSS-TTS-Nano) · [HF OpenMOSS-Team/MOSS-TTS-Nano-100M](https://huggingface.co/OpenMOSS-Team/MOSS-TTS-Nano-100M) | 0.1B (card); 142M in checkpoint | ~0.36 GB est. (BF16 + 25%) | Apache-2.0 LICENSE file; README still says "not yet licensed for redistribution"⁶ | ⚠️ | CPU real time, ONNX export |
| Kokoro-82M | [GitHub hexgrad/kokoro](https://github.com/hexgrad/kokoro) · [HF hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) | 81.8M (FP32) | ~0.4 GB est. (FP32 + 25%) | Apache-2.0 | ✅ | CPU, fixed voices, no cloning |
| Piper (medium voice) | [GitHub OHF-Voice/piper1-gpl](https://github.com/OHF-Voice/piper1-gpl) · [voices rhasspy/piper-voices](https://huggingface.co/rhasspy/piper-voices) | 15.7M (en_US-lessac-medium ONNX, 63 MB) | ~0.08 GB est. (FP32 + 25%) | Code GPL-3.0; each voice has its own dataset license⁷ | ⚠️ | CPU/edge, fast, fixed voices |
| GPT-SoVITS (v2) | [GitHub bilibili/GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) · [HF lj1995/GPT-SoVITS](https://huggingface.co/lj1995/GPT-SoVITS) | ~130M core (GPT 77.6M + SoVITS 52.9M, FP16); v5 SoVITS generator 383M | ~0.3 GB est. core (FP16 + 25%); ~1.4 GB with HuBERT + RoBERTa feature models | MIT | ✅ | Few-shot cloning, web UI |
| F5-TTS | [GitHub SWivid/F5-TTS](https://github.com/SWivid/F5-TTS) · [HF SWivid/F5-TTS](https://huggingface.co/SWivid/F5-TTS) | 337M (FP32 checkpoint) | ~1.7 GB est. (FP32 + 25%) | Code MIT; weights CC-BY-NC | ⚠️ | Zero-shot cloning, flow matching |
| OmniVoice | [GitHub k2-fsa/OmniVoice](https://github.com/k2-fsa/OmniVoice) · [HF k2-fsa/OmniVoice](https://huggingface.co/k2-fsa/OmniVoice) | 613M (FP32) | ~3.1 GB est. (FP32 + 25%) | Code Apache-2.0; weights CC-BY-NC | ⚠️ | 600+ languages, cloning, voice design |
| Zyphra ZONOS3-Mini | [GitHub Zyphra/ZONOS3-Mini](https://github.com/Zyphra/ZONOS3-Mini) · [HF Zyphra/ZONOS3-Mini](https://huggingface.co/Zyphra/ZONOS3-Mini) | 800M MoE total, ~100M active (card); 886M in LM checkpoint | ~2.2 GB est. for LM (BF16 + 25%); codec is separate⁸ | Repo MIT; weights Apache-2.0 | ✅ | Real time on phones/laptops/browser, cloning, 43 languages |
| Qwen3-TTS | [GitHub QwenLM/Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) · [HF Qwen/Qwen3-TTS-12Hz-1.7B-Base](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base) | 1.7B: 1.93B in checkpoint; 0.6B: 915M in checkpoint | 1.7B: ~4.8 GB est.; 0.6B: ~2.3 GB est. (BF16 + 25%) | Apache-2.0 | ✅ | Streaming (~97 ms), 3 s cloning, voice design, 10 languages |
| VoxCPM2 | [GitHub OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM) · [HF openbmb/VoxCPM2](https://huggingface.co/openbmb/VoxCPM2) | 2.29B (BF16) | ~8 GB VRAM (published, model card) | Apache-2.0 | ✅ | 30 languages, voice design, 48 kHz |
| fish-speech Drama 3 | [GitHub fishaudio/fish-speech](https://github.com/fishaudio/fish-speech) · [HF fishaudio/drama-3](https://huggingface.co/fishaudio/drama-3) | 35.9B MoE total, 3B active | ~52 GB est. (stored mixed FP8/BF16 weights 39.6 GB + codec 1.9 GB, + 25%) | Fish Audio Community License (non-commercial; commercial only under USD 500k annual revenue) | ⚠️ | Large MoE, expressive, cloning |

## Sources and notes

**WER source.** The average English WER comes from the Papers with Code mirror of the Hugging Face Open ASR Leaderboard ([paperswithcode.co/benchmark/open-asr-leaderboard](https://paperswithcode.co/benchmark/open-asr-leaderboard)), read on 2026-12-09. The leaderboard averages over AMI, Earnings-22, GigaSpeech, SPGISpeech, URGENT24, Voice Arena Monsoon, VoxPopuli and two private sets. Lower is better.

**Parameter counts** come from the Hugging Face API safetensors totals, or from counting tensors in the downloaded checkpoint (F5-TTS, Kokoro, MOSS-TTS-Nano, SenseVoice, Fun-ASR-Nano, ZONOS3-Mini LM, GPT-SoVITS, Piper ONNX).

**How RAM was estimated.** Where a project publishes a memory figure, the table uses it and names the source:
- Whisper: "~10 GB" required VRAM for large.
- Pocket TTS: 450 MB baseline runtime memory, 234 MB int8, from [docs/quantization.md](https://github.com/kyutai-labs/pocket-tts/blob/main/docs/quantization.md).
- VoxCPM2: "~8 GB" VRAM on the model card.
- Nemotron 3.5: "1× H100 80 GB" deployment in the model card.

Everything else is **est.**: parameter count × bytes per stored weight (BF16/FP16 = 2, FP32 = 4, FP8 = 1), plus 25% overhead for runtime and activations. For MoE models, memory depends on the total parameters, not the active ones. Real use varies with audio length, batch size and runtime.

**Footnotes**
1. **Cohere Transcribe 2 Nano** has no WER on the leaderboard mirror (shown as "—"). Cohere's [model card](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) reports 5.22% on the 7 public leaderboard sets and 5.77% on all 9. For the 2B model, the card reports 4.39% on the 7 public sets and 4.97% on all 9; the mirror lists 4.39.
2. **Nemotron 3.5 Transcribe**: the model card says "Total Parameters 34B (4.3B active), including the audio encoder". The HF safetensors total is 33.70B.
3. **Qwen3-ASR-1.7B**: the HF safetensors total is 2.35B, which includes the audio encoder.
4. **FunASR** is a toolkit. Its headline model here is **Fun-ASR-Nano-2512** (800M per its card).
5. **SenseVoice-Small weights**: under the [FunASR Model Open Source License v1.1](https://github.com/modelscope/FunASR/blob/main/MODEL_LICENSE). The maintainers' [clarification](https://github.com/QwenAudio/SenseVoice/issues/334#issuecomment-5083546605) says commercial use is permitted if the attribution and model-name rules are followed. It is marked ⚠️ because it is a custom license with conditions, not one of the permissive licenses in the legend.
6. **MOSS-TTS-Nano**: the GitHub repo has an Apache-2.0 LICENSE file, but the README still says to treat the repo as "not yet licensed for redistribution" until the LICENSE is published. Marked ⚠️ until that is resolved.
7. **Piper**: the engine is GPL-3.0. Voice licenses vary by training data. See the [commercial-use list](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/COMMERCIAL_USE.md). The lessac dataset behind en_US-lessac-medium has its own license.
8. **ZONOS3-Mini**: the LM checkpoint (lm/zonos3_mini/model.pth) holds 886M BF16 parameters. The audio codec/autoencoder files are separate and add to memory.

**Leaderboard context (2026-12-09).** The mirror's #1 is Ishiki-ASR-1.0 (13.31B) at 3.75 WER, ahead of Cohere Transcribe 2 at #2. Ishiki-ASR is not in this table because it was not part of the seed digest.

## How this is updated

When a future daily or weekly voice-model digest finds a new top STT or TTS model, add it to the matching table with the same columns. Re-sort the STT table by average WER, and update the "Last updated" date.
