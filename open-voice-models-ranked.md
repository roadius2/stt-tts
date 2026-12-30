# Open-source voice models ranked for a Canadian telephony voice agent

**Last updated: 2026-12-09**

A ranked survey of open-source (and open-weight) speech-to-text (STT) and text-to-speech (TTS) models, scored for one deployment: a bilingual Canadian phone agent on 400 concurrent lines. Commercial APIs appear in the rankings only as reference benchmarks and are labelled as such.

## Contents

1. [Deployment profile](#1-deployment-profile)
2. [Methodology and caveats](#2-methodology-and-caveats)
3. [Scoring rubric](#3-scoring-rubric)
4. [TL;DR](#4-tldr)
5. [STT ranked list](#5-stt-ranked-list)
6. [TTS ranked list](#6-tts-ranked-list)
7. [Sizing for 400 streams](#7-sizing-for-400-streams)
8. [Recommended architecture and pilot plan](#8-recommended-architecture-and-pilot-plan)
9. [Excluded, dead, or unverified projects](#9-excluded-dead-or-unverified-projects)
10. [Sources](#10-sources)

## 1. Deployment profile

| Item | Requirement |
|---|---|
| Use case | Real-time voice agent answering phone calls (STT → LLM → TTS cascade) |
| Concurrency | **400 simultaneous phone lines** |
| Audio | **8 kHz narrowband G.711 μ-law**, one speaker per channel, real-world noise, clipping, speakerphone, packet loss |
| Languages | **Canadian English (en-CA) and Canadian French (fr-CA, mostly Québécois)** |
| Licensing | **Commercial use required**, for both code and weights |
| Hosting | Self-hosted / on-prem preferred; cloud APIs acceptable only as benchmark or failover |
| Hardware | One **Mac Mini M5 Pro, 64 GB** (dev, pilot), plus **GPU clusters** (production) |

What this implies:
- STT must give interim results as audio arrives, with a final result a few hundred ms after the caller stops.
- TTS must start audio within a few hundred ms and stream. Every TTS model here outputs 16–48 kHz, so all output gets downsampled to 8 kHz μ-law; the extra bandwidth is wasted on a phone line.
- Almost every STT model is trained at 16 kHz. Phone audio must be upsampled to 16 kHz, and it remains band-limited (300–3,400 Hz), which is out of domain for most models.

## 2. Methodology and caveats

- **Freshness checks, 2026-12-09.**
  - GitHub stars, last push, archive status and latest release: from the GitHub API, or the public repo page when the API was rate-limited.
  - Hugging Face licence tags, parameter counts (safetensors totals) and lastModified: from the Hugging Face API.
  - X: about a dozen searches over posts since 2026-10-15, for new releases and practitioner reports.
- **STT accuracy sources.**
  - The Open ASR Leaderboard, via its Papers with Code mirror (<https://paperswithcode.co/benchmark/open-asr-leaderboard>). Its default average changed on 2026-11-02: it now averages 9 sets including two private ones, and LibriSpeech was dropped. Numbers quoted from older model cards or earlier research are on the old average and are labelled that way.
  - Coval's WildASR-based noisy and phone-codec benchmark. Coval measures hosted endpoints, so its latencies are not what you'd get self-hosting.
  - Model cards.
- **TTS quality source.** The Artificial Analysis Speech Arena open-weights leaderboard (Elo, read 2026-12-09). Models not on that board have no comparable naturalness number here.
- **Labels.**
  - "Vendor claim": a figure from the model's own publisher.
  - "est.": my own estimate, with the method shown.
  - "Not published": nothing was available.
  - I did not invent any number. Where a model card was gated or unreadable, the field says so.
- **8 kHz telephony WER is almost never published.** Moonshine publishes its own 8 kHz numbers, and Voxtral Realtime publishes Switchboard (telephone conversations). GigaAM publishes a Russian call-centre set, and Reson8 claims an AppTek call-centre number. Everything else must be measured on our own calls, so treat the accuracy scores as priors, not results.
- **Canadian coverage.** NVIDIA Nemotron 3.5 ASR Streaming is the only open model that names **fr-CA** as a supported locale. No open model names en-CA. Deepgram Nova-3 offers both, as a commercial reference.
- **Licences.** Code and weights are listed separately. A permissive code licence does not make the weights usable: F5-TTS, OmniVoice, XTTS-v2 and Voxtral TTS all have permissive code and non-commercial weights. Read each licence before production use; this document is not legal advice.

## 3. Scoring rubric

Each model gets points per criterion; the total is out of 100. **Hard disqualifiers cap the total at 30.** Disqualifiers are non-commercial, research-only, or revenue-capped weights. Capped models stay listed, and their raw score is shown.

### STT weights (column code in the tables)

| Code | Criterion | Max | How points are given |
|---|---|---|---|
| S | Streaming | 20 | True streaming with sub-second partials: 18–20. Pseudo-streaming (chunk re-decode, sliding window): 6–10. Batch-only: 0–4, where 4 means fast enough to run utterance-by-utterance behind a VAD |
| A | Accuracy on phone/noisy audio | 20 | Based on independent noisy/phone results (Coval) where they exist, then Switchboard/call-centre numbers, then the Open ASR average. Penalised for known clipping or noise collapse and for unpublished WER |
| L | en-CA and fr-CA | 15 | Explicit fr-CA + English: 15. English + French (generic): 10–12. English only: 5. Neither: 2 |
| Lic | Licence | 15 | Permissive code + weights (MIT/Apache/BSD): 15. CC-BY-4.0 / OpenMDW: 14. NVIDIA Open Model License: 13. Share-alike or custom conditional: 6–11. Commercial API: 5. NC/research: 0 + cap |
| C | Concurrency and cost at 400 streams | 15 | Published high streams per GPU or cheap CPU scale-out: 13–15. Medium: 8–12. No batching or very large model: 2–7 |
| H | Hardware fit (Mac Mini + GPU cluster) | 10 | Runs on both the Mac (MLX/Metal/CPU) and GPUs: 9–10. GPU-only small: 7–8. Huge: 2–4 |
| M | Maturity and activity | 5 | Active, many releases, big community: 5. Quiet or new: 2–3. Dead or retired: 0–1 |

### TTS weights

| Code | Criterion | Max | How points are given |
|---|---|---|---|
| L | Latency and streaming | 20 | True streaming with a published time to first audio of 200 ms or less: 18–20. Sentence-chunk streaming: 10–15. Batch or slow: 0–6 |
| N | Naturalness | 20 | Artificial Analysis open-weights Elo where available (≥1150: 19–20; 1050–1110: 15–17; ~1000: 12; <960: 8–10). Otherwise the vendor's evals, discounted |
| V | fr-CA / en-CA voices or cloning | 15 | French + English + zero-shot cloning (so we can clone licensed Québécois and Canadian English voices): 12–13. French without cloning, or with weak voices: 6–11. English only: 3–5 |
| Lic | Licence | 15 | As for STT |
| C | Concurrency and cost | 15 | CPU-scalable or very small: 14–15. Mid-size GPU: 8–12. Large: 2–7 |
| H | Hardware fit | 10 | As for STT |
| M | Maturity and activity | 5 | As for STT |

Commercial references get Lic = 5 (a commercial API, self-hosting only by enterprise deal). Their C score reflects per-minute or per-character cost at 400 lines.

## 4. TL;DR

**Top 5 STT** (score / 100):
1. **NVIDIA Nemotron 3.5 ASR Streaming 0.6B** — 88
2. **Kyutai stt-1b-en_fr** — 82
3. **Deepgram Nova-3** (commercial reference, not open source) — 79
4. **Nemotron ASR Streaming EN 0.6B (v2603)** — 79
5. **Moonshine v2 Streaming Medium** — 78

**Top 5 TTS** (score / 100):
1. **Kyutai Pocket TTS** — 86
2. **Zyphra ZONOS3-Mini** — 86
3. **Kyutai TTS 1.6B en_fr (DSM)** — 82
4. **Gradium Phonon 31M (English)** — 81
5. **Qwen3-TTS (0.6B / 1.7B)** — 80

**Bottom line**

- **STT:** NVIDIA **Nemotron 3.5 ASR Streaming 0.6B** on the GPU cluster is the clear primary.
  - It's the only open model with fr-CA, native cache-aware streaming, a commercial licence, and published concurrency of hundreds of streams per H100.
  - It must be fine-tuned with clipping augmentation, because it collapses on clipped audio in Coval's test.
  - **Kyutai stt-1b-en_fr** is the bilingual fallback, and it also runs on the Mac. Deepgram Nova-3 (en-CA/fr-CA) is the commercial bar to beat.
- **TTS:** **Kyutai Pocket TTS** is the primary, on a CPU pool with cloned, licensed en-CA and fr-CA voices.
  - **ZONOS3-Mini** is the GPU alternative, with an 80 ms time to first audio.
  - The top-quality open models on Artificial Analysis are all off-limits commercially: Fish Drama 3, Breeze TTS 2, Voxtral TTS, and the Phonon French model.
  - The best commercially usable model by Elo is **Ming-3.0-tts (MIT)**, but its streaming is unverified.
- **No open model publishes 8 kHz Canadian results.** A pilot on our own calls decides the final picks (section 8).

## 5. STT ranked list

Summary table. Components: S = streaming, A = accuracy, L = languages, Lic = licence, C = concurrency, H = hardware, M = maturity. Commercial references are marked *(commercial reference, not open source)*.

| Rank | Model | Score | Streaming | WER (source) | en-CA / fr-CA | License (code / weights) | Hardware | S/A/L/Lic/C/H/M |
|---|---|---|---|---|---|---|---|---|
| 1 | [NVIDIA Nemotron 3.5 ASR Streaming 0.6B](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) | **88** | True | Open ASR (PwC mirror, new 9-set default avg): 11.1. English-only sibling at 80 ms→1.12 s: 8.43→6.93 (earlier default avg). FLEURS en 9.43–7.91, fr … | 40 locales. **en-US/en-GB and fr-FR + fr-CA explicitly 'transcription-ready'**; no en-CA locale named | Apache-2.0 (NeMo) / OpenMDW-1.1: commercial OK | NVIDIA GPU; about 4 GB at batch 32. Vendor claim: 240–2,400 streams per H100, depending on chunk size. … | 20/12/15/14/15/7/5 |
| 2 | [Kyutai stt-1b-en_fr](https://huggingface.co/kyutai/stt-1b-en_fr) | **82** | True | Not published for the 1B model (the 2.6B-en scores 6.4 on the older OpenASR average). Fisher (telephone) data in training | English + French (no locale tuning stated) | Apache-2.0 / MIT (repo) / CC-BY-4.0: commercial OK with attribution | GPU: 64 connections at 3× real time on an L40S (Unmute); 'an H100 can process 400 streams' (vendor claim). … | 18/11/12/14/14/10/3 |
| 3 | [Deepgram Nova-3](https://deepgram.com/pricing) *(commercial reference, not open source)* | **79** | True | Coval WildASR: phone codec 7.3%, clipped 15.1%, clean 6.0%; Coval overall 5.4% (27th of 34) | **en-CA and fr-CA available** | n/a / Commercial API; self-hosting on Enterprise plan only | None (cloud), or Enterprise self-host | 18/14/15/5/12/10/5 |
| 4 | [Nemotron ASR Streaming EN 0.6B (v2603)](https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b) | **79** | True | Open ASR mirror 7.47 (new default avg); earlier avg 8.43 (80 ms) → 6.93 (1.12 s) | English only | Apache-2.0 (NeMo) / NVIDIA Open Model License: commercial OK | NVIDIA GPU, same footprint as the 3.5 model | 20/14/5/13/15/7/5 |
| 5 | [Moonshine v2 Streaming Medium](https://huggingface.co/moonshine-ai/moonshine-streaming-medium) | **78** | True | Open ASR 6.65 (vendor, older avg). The only project that publishes its own 8 kHz numbers | English only for streaming. Other STT languages: es, de, zh, ja, ko, vi, tl, uk, ar. **No French** | MIT (legacy non-English models NC) / MIT (English streaming models) | CPU or Apple Silicon, under 1 GB | 20/12/5/15/12/10/4 |
| 6 | [Moonshine v2 Streaming Small](https://huggingface.co/moonshine-ai/moonshine-streaming-small) | **77** | True | Open ASR 7.84 (vendor, older avg) | English only | MIT / MIT | CPU / Apple Silicon | 20/10/5/15/13/10/4 |
| 7 | [Voxtral Mini 4B Realtime 2602](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) | **76** | True | Switchboard (telephone) 11.65, CHiME-4 10.50, FLEURS en 4.90 / fr 6.42 (card). Open ASR mirror 9.72 | 13 languages incl. French (no locale tuning) | Apache-2.0 / Apache-2.0 | GPU with ≥16 GB, vLLM with WebSocket streaming | 18/13/12/15/8/6/4 |
| 8 | [GigaAM-v4 (RNN-T)](https://huggingface.co/ai-sage/GigaAM-v4) | **75** | True | Open ASR mirror 7.28 (full context). Russian call-centre 6.71 (card). English streaming WER not published | Russian + English. No French | MIT / MIT | CPU/GPU, small | 18/11/5/15/14/9/3 |
| 9 | [Sherpa-ONNX streaming Zipformer / Paraformer (k2)](https://github.com/k2-fsa/sherpa-onnx) | **75** | True | Not published for telephony; Open ASR mirror lists a Zipformer-XL 290M at 8.07 (offline) | Pretrained en, fr (Kroko community models), zh, ko, others | Apache-2.0 / Varies by model: k2 models mostly Apache; Kroko models CC-BY-SA | CPU, ARM, mobile, also GPU | 20/5/10/11/14/10/5 |
| 10 | [Qwen3-ASR 1.7B](https://github.com/QwenLM/Qwen3-ASR) | **75** | Pseudo | Open ASR mirror 6.15; Coval 2.4%; LibriSpeech streaming 1.95/4.51. Coval noisy-audio blog: hosted 'Qwen3 ASR Fast' 3.5% clean, 5.4% clipped, 3.5% … | 52 languages and dialects incl. French | Apache-2.0 / Apache-2.0 | GPU, vLLM. No batching in streaming mode | 10/20/12/15/8/6/4 |
| 11 | [Parakeet-TDT-0.6B-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) | **73** | Pseudo | Open ASR mirror 6.95. Trelis Research on X: 'look good on benchmarks but are poor in practise' | 25 European languages incl. French | Apache-2.0 / CC-BY-4.0 | GPU (very high RTFx: 14,320) or CPU via ONNX/sherpa | 6/14/12/14/14/8/5 |
| 12 | [Parakeet-unified-en-0.6b](https://huggingface.co/nvidia/parakeet-unified-en-0.6b) | **73** | True | Card lists per-set WER at 1.12 s latency (average not copied here) | English only | Apache-2.0 / NVIDIA Open Model License | NVIDIA GPU | 18/13/5/13/13/7/4 |
| 13 | [Vosk (Kaldi)](https://github.com/alphacep/vosk-api) | **73** | True | 5.7% LibriSpeech; 29.8% on Vosk's own call-centre set | 20+ incl. en-US, fr (no CA models) | Apache-2.0 / Apache-2.0 (most models) | CPU, Raspberry Pi, Android | 18/3/10/15/14/10/3 |
| 14 | [Parakeet-Realtime-EOU-120M](https://huggingface.co/nvidia/parakeet_realtime_eou_120m-v1) | **73** | True | 9.30 avg on OpenASR sets at 160 ms (card) | English only | Apache-2.0 / NVIDIA Open Model License | GPU (tiny) | 20/8/5/13/15/8/4 |
| 15 | [Moonshine v2 Streaming Tiny](https://huggingface.co/moonshine-ai/moonshine-streaming-tiny) | **72** | True | Open ASR 12.0 (vendor) | English (plus tiny es/de/ja/zh/vi/ar/tl variants) | MIT / MIT | CPU/MCU | 20/4/5/15/14/10/4 |
| 16 | [Kroko-ASR (Banafo) streaming Zipformer](https://huggingface.co/Banafo/Kroko-ASR) | **72** | True | Not published for streaming; the offline XL-EN scores 6.59 on the Open ASR mirror | en, fr, de, es, pt | Engine open source / Community models CC-BY-SA; better models commercial/OEM | CPU, mobile, WASM | 20/5/11/9/14/10/3 |
| 17 | [Parakeet-TDT-0.6B-v3 fine-tunes: Fluid Speech Pro](https://huggingface.co/FluidVoice-Labs/fluid-speech-pro) | **71** | Pseudo | Open ASR mirror 6.06; URGENT24 noisy 9.83 (card) | 25 European incl. French | n/a / CC-BY-4.0: 'ready for commercial use' | GPU/CPU (ONNX, GGUF, CoreML builds) | 6/15/12/14/14/8/2 |
| 18 | [Moondream Parakeet Ultra](https://huggingface.co/moondream/parakeet-ultra) | **71** | Pseudo | Open ASR mirror 5.80; 9 MUSAN noise conditions 5.82 (card) | 25 European incl. French | n/a / CC-BY-4.0 | GPU/CPU, MLX, CoreML, GGUF | 6/15/12/14/14/8/2 |
| 19 | [Granite Speech 5.0 470M TurboCTC (IBM)](https://huggingface.co/ibm-granite/granite-speech-5.0-470m-turboctc) | **71** | Batch | Open ASR mirror 7.41 (an -nc variant 6.98); card: 5.51 English (IBM's own avg) | en, fr, de, es, pt, it, ja | Apache-2.0 / Apache-2.0 (the '-nc' variant is non-commercial) | CPU/GPU, laptop-class | 4/13/12/15/15/8/4 |
| 20 | [Deepgram Flux](https://deepgram.com/pricing) *(commercial reference, not open source)* | **70** | True | Coval: phone codec 7.9%, clipped 18.4%, clean 5.3% | English (multilingual status not verified) | n/a / Commercial; self-host Enterprise only | Cloud | 20/12/6/5/12/10/5 |
| 21 | [Deepgram Nova-2](https://deepgram.com) *(commercial reference, not open source)* | **69** | True | Coval 7.4% overall; has a 'phonecall' variant | Multilingual (en-CA/fr-CA for Nova-2 not verified) | n/a / Commercial | Cloud | 18/11/10/5/12/10/3 |
| 22 | [Rumble-2-Flash (Reson8)](https://huggingface.co/Reson8/Rumble-2-Flash) | **68** | Batch | 6.60 on Open ASR (card); AppTek 302 h call-centre 7.86% vs Nemotron 3.5 Transcribe 7.78% (vendor claim); French 7.21 avg (card) | 40+ incl. French | n/a / Apache-2.0 | GPU, vLLM/Transformers | 4/15/12/15/13/7/2 |
| 23 | [Cohere Transcribe 2 (2B) / Nano (456M)](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) *(open-weight Apache-2.0; batch-only reference)* | **68** | Batch | Open ASR 4.39 (2B, #2 on mirror); Nano 5.22 (card, 7 public sets) | 14 incl. French | Apache-2.0 / Apache-2.0 | GPU (vLLM repos); Nano runs on consumer devices | 4/18/12/15/9/7/3 |
| 24 | [k2 / icefall (Next-gen Kaldi)](https://github.com/k2-fsa/icefall) | **67** | True | Recipe-dependent | Train your own | Apache-2.0 / Apache-2.0 | GPU to train; CPU to serve via sherpa-onnx | 16/4/8/15/12/9/3 |
| 25 | [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | **64** | Pseudo | As Whisper | 99 incl. French | MIT / MIT | CPU, Metal, CUDA, Vulkan, WASM | 6/10/12/15/6/10/5 |
| 26 | [Granite Speech 5.0 2B (IBM)](https://huggingface.co/ibm-granite/granite-speech-5.0-2b) | **63** | Batch | 5.06 English avg (IBM, Oct 2026) | en, fr, de, es, pt, ja | Apache-2.0 / Apache-2.0 | GPU; also llama.cpp, mlx-audio, ONNX, GGUF | 2/16/12/15/7/7/4 |
| 27 | [WhisperLiveKit](https://github.com/QuentinFuxa/WhisperLiveKit) | **63** | Pseudo | Inherits the backend (e.g. large-v3-turbo 8.75) | Whisper's 99 incl. French | Apache-2.0 / MIT (Whisper) | GPU, or Mac via MLX-whisper | 8/11/12/14/6/7/5 |
| 28 | [faster-whisper (CTranslate2)](https://github.com/SYSTRAN/faster-whisper) | **63** | Batch | As Whisper | 99 incl. French | MIT / MIT | CPU/GPU, int8 | 3/11/12/15/9/8/5 |
| 29 | [WhisperLive (Collabora)](https://github.com/collabora/WhisperLive) | **63** | Pseudo | As backend | 99 | MIT / MIT | GPU | 8/11/12/15/6/7/4 |
| 30 | [Canary-1B-v2](https://huggingface.co/nvidia/canary-1b-v2) | **63** | Batch | Open ASR mirror 8.43 | 25 European incl. French | Apache-2.0 / CC-BY-4.0 | GPU | 4/11/12/14/11/7/4 |
| 31 | [Canary-1B-flash](https://huggingface.co/nvidia/canary-1b-flash) | **63** | Batch | Not on current mirror | en, de, es, fr | Apache-2.0 / CC-BY-4.0 | GPU | 4/11/12/14/12/7/3 |
| 32 | [SpeechBrain](https://github.com/speechbrain/speechbrain) | **63** | True | Not published for telephony | Train your own | Apache-2.0 / Apache-2.0 (most) | Any | 14/4/8/15/10/8/4 |
| 33 | [Kaldi (classic)](https://github.com/kaldi-asr/kaldi) | **62** | True | n/a | Train your own | Apache-2.0 / n/a | CPU | 16/3/6/15/12/9/1 |
| 34 | [Granite Speech 4.0 1B / 4.1 2B (+plus, NAR)](https://huggingface.co/ibm-granite/granite-speech-4.1-2b) | **61** | Batch | Open ASR mirror: 4.1-2b 7.03, 4.1-2b-nar 7.16, 4.0-1b 7.69 | en, fr, de, es, pt, ja | Apache-2.0 / Apache-2.0 | GPU; GGUF | 2/13/12/15/8/7/4 |
| 35 | [Whisper large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo) | **60** | Batch | Open ASR mirror 8.75 | 99 incl. French | MIT / MIT | GPU ~6 GB est.; Mac via MLX | 2/10/12/15/8/8/5 |
| 36 | [Nemotron 3.5 Transcribe 30B-A4B](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B) | **59** | Batch | Open ASR mirror 6.13; call-centre 7.78 (per Reson8's runs) | 40 incl. French (fr-CA for this model not verified) | Apache-2.0 / OpenMDW-1.1 | 1× H100 80 GB serving target | 2/18/12/14/5/3/5 |
| 37 | [SimulStreaming (ÚFAL)](https://github.com/ufal/SimulStreaming) | **58** | Pseudo | As Whisper | 99 | MIT (GitHub) — a release tagged 'nc' … / MIT | GPU | 8/11/12/12/5/7/3 |
| 38 | [Whisper large-v3 (openai/whisper)](https://github.com/openai/whisper) | **58** | Batch | Open ASR mirror 8.24 | 99 incl. French | MIT / Apache-2.0 (HF card) | ~10 GB VRAM (README) | 2/11/12/15/6/7/5 |
| 39 | [OWSM v4 / OWSM-CTC v4 1B (ESPnet)](https://huggingface.co/espnet/owsm_ctc_v4_1B) | **58** | Batch | Open ASR mirror 9.26 (CTC v4) | Multilingual incl. French | Apache-2.0 / CC-BY-4.0 | GPU | 4/9/11/14/10/7/3 |
| 40 | [whisper_streaming (ÚFAL)](https://github.com/ufal/whisper_streaming) | **58** | Pseudo | As Whisper | 99 incl. French | MIT / MIT | GPU | 6/11/12/15/5/7/2 |
| 41 | [Multitalker Parakeet Streaming 0.6B](https://huggingface.co/nvidia/multitalker-parakeet-streaming-0.6b-v1) | **57** | True | Not published here | English | Apache-2.0 / NVIDIA Open Model License | GPU; one instance per speaker | 18/6/5/13/6/7/2 |
| 42 | [Fun-ASR-Nano-2512 (FunASR)](https://huggingface.co/FunAudioLLM/Fun-ASR-Nano-2512) | **56** | Batch | Open ASR mirror 8.54 | zh, en, ja, ko, yue, vi… (multilingual MLT-Nano separate) | MIT (toolkit) / Apache-2.0 | GPU; GGUF | 4/10/5/15/10/8/4 |
| 43 | [FunASR Paraformer-streaming](https://github.com/modelscope/FunASR) | **56** | True | n/a for English | Chinese (+ some English) | MIT / FunASR Model License | CPU/GPU | 18/2/2/8/13/9/4 |
| 44 | [distil-whisper large-v3.5](https://huggingface.co/distil-whisper/distil-large-v3.5) | **55** | Batch | Open ASR mirror 7.21 | English | MIT / MIT | GPU/CPU | 3/12/5/15/10/8/2 |
| 45 | [MOSS-Transcribe-Diarize](https://huggingface.co/OpenMOSS-Team/MOSS-Transcribe-Diarize) | **55** | Batch | Open ASR mirror 6.91 | en, zh primary; 50+ | Apache-2.0 / Apache-2.0 | GPU | 0/13/10/15/7/7/3 |
| 46 | [WhisperX](https://github.com/m-bain/whisperX) | **55** | Batch | As Whisper | 99 | BSD-2-Clause / MIT (Whisper); pyannote models gated | GPU | 1/11/12/14/6/7/4 |
| 47 | [Voxtral Mini 3B (2507)](https://huggingface.co/mistralai/Voxtral-Mini-3B-2507) | **54** | Batch | Open ASR mirror 8.32 | 8 incl. French | Apache-2.0 / Apache-2.0 | GPU ~10 GB est. | 0/12/12/15/5/6/4 |
| 48 | [Granite Speech 3.3 2B / 8B](https://huggingface.co/ibm-granite/granite-speech-3.3-2b) | **54** | Batch | Not on current mirror | en, fr, de, es, pt | Apache-2.0 / Apache-2.0 | GPU | 2/11/12/15/6/6/2 |
| 49 | [orukqwen-asr-1.7b](https://huggingface.co/oruk/orukqwen-asr-1.7b) | **54** | Batch | Open ASR mirror 4.76 (#3) | English | n/a / Apache-2.0 | GPU | 2/17/5/15/8/6/1 |
| 50 | [SenseVoice-Small](https://github.com/QwenAudio/SenseVoice) | **51** | Batch | Not on mirror | zh, yue, en, ja, ko. No French | MIT / FunASR Model License v1.1 (commercial with attribution) | CPU/GPU; llama.cpp runtime | 4/7/5/8/14/9/4 |
| 51 | [wav2vec2 / XLS-R (Meta)](https://huggingface.co/facebook/wav2vec2-large-960h-lv60-self) | **51** | Pseudo | Not on mirror | English model; XLS-R base for French fine-tunes | MIT (fairseq, archived) / Apache-2.0 (960h); XLS-R CC-BY-NC? check per checkpoint | CPU/GPU | 6/4/8/12/12/8/1 |
| 52 | [SOV-Transcribe-1 (Salesforce)](https://huggingface.co/salesforce-sovereign-intelligence/SOV-Transcribe-1) | **49** | Batch | Open ASR mirror 5.44; #1 open-weight non-streaming on Artificial Analysis (card) | en, fr, de, es, it, pt, nl | Apache-2.0 / Apache-2.0 | Multi-GPU est. | 0/16/12/15/2/2/2 |
| 53 | [Phi-4-multimodal-instruct](https://huggingface.co/microsoft/Phi-4-multimodal-instruct) | **48** | Batch | Not on current mirror | Speech: en, zh, de, fr, it, ja, es, pt | MIT / MIT | GPU | 0/10/12/15/4/5/2 |
| 54 | [Voxtral Small 24B](https://huggingface.co/mistralai/Voxtral-Small-24B-2507) | **47** | Batch | Open ASR mirror 7.44 | 8 incl. French | Apache-2.0 / Apache-2.0 | ≥55 GB GPU est. | 0/13/12/15/2/2/3 |
| 55 | [Ultravox v0.6 (speech-LLM)](https://github.com/fixie-ai/ultravox) | **45** | Streaming | n/a | 42 | MIT / MIT adapter; Llama 3.1 licence on backbone | GPU | 12/0/10/11/5/5/2 |
| 56 | [Ishiki-ASR-1.0](https://huggingface.co/ishiki-labs/ishiki-asr-1.0) | **44** | Batch | Open ASR mirror 3.75 (#1) | English | n/a / CC-BY-4.0 | 24.8 GiB BF16, H100-class | 0/17/5/14/3/3/2 |
| 57 | [FireRedASR](https://github.com/FireRedTeam/FireRedASR) | **42** | Batch | Not on mirror | zh, en | Apache-2.0 / Apache-2.0 | GPU | 0/6/4/15/8/7/2 |
| 58 | [Dolphin (DataoceanAI)](https://github.com/DataoceanAI/Dolphin) | **40** | Batch | n/a | 40 Eastern languages | Apache-2.0 / Apache-2.0 | GPU/CPU | 0/3/2/15/10/8/2 |
| 59 | [Gemma 3n / Gemma 4 E4B audio](https://huggingface.co/google/gemma-3n-E4B-it) | **39** | Batch | Open ASR mirror 13.2 (gemma-4-E4B-it) | Multilingual | Gemma terms / Gemma licence (commercial with use policy; gated) | GPU/Mac | 0/6/10/9/4/7/3 |
| 60 | [Step-Audio 2 mini](https://huggingface.co/stepfun-ai/Step-Audio-2-mini) | **35** | Batch | Not on mirror | en, zh | Apache-2.0 / Apache-2.0 | GPU | 0/7/4/15/3/4/2 |
| 61 | [Kimi-Audio 7B](https://github.com/MoonshotAI/Kimi-Audio) | **30** | Batch | n/a | en, zh | Not declared on GitHub / MIT (HF) | GPU | 0/7/4/12/3/4/0 |
| 62 | [VibeVoice-ASR 7B](https://huggingface.co/microsoft/VibeVoice-ASR) | **30** (capped: research-only use statement; raw 39) | Batch | Open ASR mirror 9.54 | 51 | MIT / MIT, but README: research and development only | ~22 GB est. | 0/10/12/6/4/4/3 |
| 63 | [CrisperWhisper](https://github.com/nyrahealth/CrisperWhisper) | **30** (capped: non-commercial weights; raw 34) | Batch | n/a | en, de | Not declared / CC-BY-NC-4.0 | GPU | 2/11/5/0/6/7/3 |
| 64 | [Canary-1B (original)](https://huggingface.co/nvidia/canary-1b) | **30** (capped: non-commercial weights; raw 45) | Batch | n/a | en, de, es, fr | Apache-2.0 / CC-BY-NC-4.0 | GPU | 4/10/12/0/10/7/2 |
| 65 | [Meta MMS-1b-all](https://huggingface.co/facebook/mms-1b-all) | **30** (capped: non-commercial weights; raw 36) | Batch | n/a | 1,100+ | MIT / CC-BY-NC-4.0 | GPU | 4/5/10/0/10/7/0 |
| 66 | [SeamlessM4T v2 / SeamlessStreaming](https://github.com/facebookresearch/seamless_communication) | **30** (capped: non-commercial weights; raw 42) | Streaming | n/a | ~100 incl. French | Mixed (MIT/CC-BY-NC) / CC-BY-NC-4.0 | GPU | 12/7/12/0/5/5/1 |

### STT detail entries (rank order)

### STT #1. NVIDIA Nemotron 3.5 ASR Streaming 0.6B — **88**

- **Get it:** <https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b> · <https://github.com/NVIDIA-NeMo/Speech>
- **Parameters:** 638M (HF safetensors)
- **Architecture:** Cache-aware FastConformer encoder + RNN-T decoder
- **Streaming:** True streaming
- **First-token / chunk latency:** Chunk set at run time: 80 / 160 / 320 / 560 / 1,120 ms (att_context_size), no retraining
- **WER:** Open ASR (PwC mirror, new 9-set default avg): 11.1. English-only sibling at 80 ms→1.12 s: 8.43→6.93 (earlier default avg). FLEURS en 9.43–7.91, fr 10.97–9.03. Coval WildASR: +29.4 pts WER on clipped audio
- **Languages:** 40 locales. **en-US/en-GB and fr-FR + fr-CA explicitly 'transcription-ready'**; no en-CA locale named
- **License:** code: Apache-2.0 (NeMo); weights: OpenMDW-1.1: commercial OK
- **Hardware:** NVIDIA GPU; about 4 GB at batch 32. Vendor claim: 240–2,400 streams per H100, depending on chunk size. Expects 16 kHz input
- **Last commit / update:** NeMo pushed 2026-12-09; HF card 2026-09-10
- **Community activity:** High (NeMo ★18.8k, 424 open issues, v3.0.0 Aug 2026; card 1.3k likes, 388k downloads)
- **Score breakdown:** 20 + 12 + 15 + 14 + 15 + 7 + 5 = 88
- **Strengths for us:** The only open model that names fr-CA. Native streaming with a latency you choose at run time. Mature serving (NeMo, Riva/NIM; community VoxASR CUDA runtime on X, 2026-12-08). The best published concurrency per GPU.
- **Gaps / difficulties:** Collapses on clipped audio (Coval +29.4 pts), and loud callers on cheap handsets clip. The multilingual checkpoint scores 11.1 on the new leaderboard average, worse than the English-only sibling's 7.47. Trained on 16 kHz, so 8 kHz G.711 must be upsampled, and band-limited audio is out of domain. No Mac/MLX path verified.
- **What we could enhance:** Fine-tune on 50–100 h of our own transcribed calls per language (NVIDIA says 10–50 h already gives gains), with clipping, μ-law and packet-loss augmentation. Upsample to 16 kHz with soxr. FP16/FP8 with TensorRT through Riva/Triton. Add an en-CA vocabulary or word-boosting list (street names, product names).

### STT #2. Kyutai stt-1b-en_fr — **82**

- **Get it:** <https://huggingface.co/kyutai/stt-1b-en_fr> · <https://github.com/kyutai-labs/delayed-streams-modeling>
- **Parameters:** 989M
- **Architecture:** Delayed Streams Modeling (decoder-only over Mimi tokens), with a semantic VAD
- **Streaming:** True streaming
- **First-token / chunk latency:** Fixed 0.5 s delay
- **WER:** Not published for the 1B model (the 2.6B-en scores 6.4 on the older OpenASR average). Fisher (telephone) data in training
- **Languages:** English + French (no locale tuning stated)
- **License:** code: Apache-2.0 / MIT (repo); weights: CC-BY-4.0: commercial OK with attribution
- **Hardware:** GPU: 64 connections at 3× real time on an L40S (Unmute); 'an H100 can process 400 streams' (vendor claim). MLX build for Mac; Rust/candle server
- **Last commit / update:** Repo pushed 2026-01-26; HF 2025-11-18
- **Community activity:** Medium-low (★3.1k; quiet since January)
- **Score breakdown:** 18 + 11 + 12 + 14 + 14 + 10 + 3 = 82
- **Strengths for us:** English and French in one streaming model, with built-in end-of-turn detection. A vendor claim of 400 streams on one H100 matches our target. Runs on the Mac Mini through MLX, so dev and pilot need no GPU. Some telephone-conversation training data.
- **Gaps / difficulties:** No published WER for this checkpoint. Fixed 0.5 s delay. Quiet repo. No fr-CA-specific data; Québécois vocabulary and accent are untested.
- **What we could enhance:** Fine-tune with the DSM training code if Kyutai publishes it (not verified). Otherwise run it as the Mac/edge path and the A/B baseline. Measure WER on 8 kHz→16 kHz upsampled calls. Use int8/4-bit MLX on the Mac.

### STT #3. Deepgram Nova-3 (commercial reference, not open source) — **79**

- **Get it:** <https://deepgram.com/pricing>
- **Parameters:** Not published
- **Architecture:** Proprietary
- **Streaming:** True streaming
- **First-token / chunk latency:** Coval time to first token 973 ms (hosted)
- **WER:** Coval WildASR: phone codec 7.3%, clipped 15.1%, clean 6.0%; Coval overall 5.4% (27th of 34)
- **Languages:** **en-CA and fr-CA available**
- **License:** code: n/a; weights: Commercial API; self-hosting on Enterprise plan only
- **Hardware:** None (cloud), or Enterprise self-host
- **Last commit / update:** n/a
- **Community activity:** Commercial
- **Score breakdown:** 18 + 14 + 15 + 5 + 12 + 10 + 5 = 79
- **Strengths for us:** Explicit en-CA and fr-CA models, keyterm prompting, redaction, streaming diarization, no operations work.
- **Gaps / difficulties:** Per-minute cost at 400 lines (see sizing). Data leaves the building unless Enterprise self-host. Mid-pack on noisy-audio accuracy.
- **What we could enhance:** Use as the cloud fallback and the accuracy bar in the pilot. Keyterm prompting costs $0.0013/min extra.

### STT #4. Nemotron ASR Streaming EN 0.6B (v2603) — **79**

- **Get it:** <https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b>
- **Parameters:** 618M
- **Architecture:** Cache-aware FastConformer + RNN-T
- **Streaming:** True streaming
- **First-token / chunk latency:** 80 ms – 1.12 s chunks
- **WER:** Open ASR mirror 7.47 (new default avg); earlier avg 8.43 (80 ms) → 6.93 (1.12 s)
- **Languages:** English only
- **License:** code: Apache-2.0 (NeMo); weights: NVIDIA Open Model License: commercial OK
- **Hardware:** NVIDIA GPU, same footprint as the 3.5 model
- **Last commit / update:** HF 2026-08-05 (March 2026 checkpoint)
- **Community activity:** High (639 likes, 90k downloads)
- **Score breakdown:** 20 + 14 + 5 + 13 + 15 + 7 + 5 = 79
- **Strengths for us:** Better English accuracy than the multilingual 3.5 model at the same cost. Same serving stack.
- **Gaps / difficulties:** No French: a second model is needed for fr-CA lines. Same clipping and 16 kHz caveats.
- **What we could enhance:** Use for English lines if the pilot shows a clear WER win over 3.5. Same fine-tuning and augmentation recipe.

### STT #5. Moonshine v2 Streaming Medium — **78**

- **Get it:** <https://huggingface.co/moonshine-ai/moonshine-streaming-medium> · <https://github.com/moonshine-ai/moonshine>
- **Parameters:** 266M (HF; marketed as 245M)
- **Architecture:** Sliding-window streaming encoder + decoder
- **Streaming:** True streaming
- **First-token / chunk latency:** 258 ms on an Apple M3 (vendor)
- **WER:** Open ASR 6.65 (vendor, older avg). The only project that publishes its own 8 kHz numbers
- **Languages:** English only for streaming. Other STT languages: es, de, zh, ja, ko, vi, tl, uk, ar. **No French**
- **License:** code: MIT (legacy non-English models NC); weights: MIT (English streaming models)
- **Hardware:** CPU or Apple Silicon, under 1 GB
- **Last commit / update:** Repo pushed 2026-11-10; v0.1.6 2026-11-06
- **Community activity:** High (★11.7k)
- **Score breakdown:** 20 + 12 + 5 + 15 + 12 + 10 + 4 = 78
- **Strengths for us:** Real streaming on a CPU or a Mac. MIT. Tiny RAM. Published 8 kHz results.
- **Gaps / difficulties:** No French at all. Concurrency per CPU core is not published.
- **What we could enhance:** Use for English lines on CPU or Mac capacity. Fine-tune on 8 kHz calls (training code availability not verified). Quantize to int8 ONNX.

### STT #6. Moonshine v2 Streaming Small — **77**

- **Get it:** <https://huggingface.co/moonshine-ai/moonshine-streaming-small>
- **Parameters:** 140M (HF; marketed 123M)
- **Architecture:** Sliding-window streaming encoder-decoder
- **Streaming:** True streaming
- **First-token / chunk latency:** 148 ms on M3 (vendor)
- **WER:** Open ASR 7.84 (vendor, older avg)
- **Languages:** English only
- **License:** code: MIT; weights: MIT
- **Hardware:** CPU / Apple Silicon
- **Last commit / update:** HF 2026-02-10
- **Community activity:** High (repo)
- **Score breakdown:** 20 + 10 + 5 + 15 + 13 + 10 + 4 = 77
- **Strengths for us:** Cheaper than Medium for similar latency.
- **Gaps / difficulties:** No French. Lower accuracy.
- **What we could enhance:** As for Medium.

### STT #7. Voxtral Mini 4B Realtime 2602 — **76**

- **Get it:** <https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602>
- **Parameters:** 4.43B
- **Architecture:** Causal audio encoder + sliding-window LLM decoder
- **Streaming:** True streaming
- **First-token / chunk latency:** Configurable 240 ms – 2.4 s; 480 ms recommended
- **WER:** Switchboard (telephone) 11.65, CHiME-4 10.50, FLEURS en 4.90 / fr 6.42 (card). Open ASR mirror 9.72
- **Languages:** 13 languages incl. French (no locale tuning)
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU with ≥16 GB, vLLM with WebSocket streaming
- **Last commit / update:** HF 2026-03-11 (Arabic variant 2026-12-01)
- **Community activity:** High (1.26M downloads)
- **Score breakdown:** 18 + 13 + 12 + 15 + 8 + 6 + 4 = 76
- **Strengths for us:** The only open model with a published Switchboard (telephone conversation) number. Apache. French.
- **Gaps / difficulties:** 4.4B parameters means more GPU per stream. Throughput at concurrency is not published. 11.65 on Switchboard is not great.
- **What we could enhance:** FP8 in vLLM. Fine-tune on calls (LoRA on the decoder). Measure streams per GPU in the pilot.

### STT #8. GigaAM-v4 (RNN-T) — **75**

- **Get it:** <https://huggingface.co/ai-sage/GigaAM-v4>
- **Parameters:** 239M
- **Architecture:** Zapformer (Conformer variant) encoder, RNN-T / CTC heads
- **Streaming:** True streaming
- **First-token / chunk latency:** 160 / 320 / 640 ms chunks (card)
- **WER:** Open ASR mirror 7.28 (full context). Russian call-centre 6.71 (card). English streaming WER not published
- **Languages:** Russian + English. No French
- **License:** code: MIT; weights: MIT
- **Hardware:** CPU/GPU, small
- **Last commit / update:** HF 2026-11-27
- **Community activity:** Medium (new; GGUF/ONNX/CoreML ports already on HF)
- **Score breakdown:** 18 + 11 + 5 + 15 + 14 + 9 + 3 = 75
- **Strengths for us:** A small, MIT, true-streaming model with a published call-centre result (Russian).
- **Gaps / difficulties:** No French. English is a secondary language. Streaming English WER not published.
- **What we could enhance:** Fine-tune English and French on our calls (the architecture is small enough to do it cheaply). Worth a quick look as an English CPU path.

### STT #9. Sherpa-ONNX streaming Zipformer / Paraformer (k2) — **75**

- **Get it:** <https://github.com/k2-fsa/sherpa-onnx>
- **Parameters:** 20–70M per model (typical)
- **Architecture:** Streaming transducer (Zipformer), streaming Paraformer, CTC
- **Streaming:** True streaming
- **First-token / chunk latency:** Set by chunk size (typically 160–640 ms), not published as one figure
- **WER:** Not published for telephony; Open ASR mirror lists a Zipformer-XL 290M at 8.07 (offline)
- **Languages:** Pretrained en, fr (Kroko community models), zh, ko, others
- **License:** code: Apache-2.0; weights: Varies by model: k2 models mostly Apache; Kroko models CC-BY-SA
- **Hardware:** CPU, ARM, mobile, also GPU
- **Last commit / update:** Pushed 2026-12-09; v2.0.4 2026-12-09
- **Community activity:** High (★16.5k, 682 open issues)
- **Score breakdown:** 20 + 5 + 10 + 11 + 14 + 10 + 5 = 75
- **Strengths for us:** The most deployable streaming runtime: C++, every platform, WebSocket server included. Also runs Nemotron/Parakeet exports.
- **Gaps / difficulties:** The bundled small models are well behind 2026 accuracy. No Canadian data.
- **What we could enhance:** Use as the runtime; train a Zipformer on our calls with icefall (100–1,000 h for a from-scratch model). int8 ONNX.

### STT #10. Qwen3-ASR 1.7B — **75**

- **Get it:** <https://github.com/QwenLM/Qwen3-ASR> · <https://huggingface.co/Qwen/Qwen3-ASR-1.7B>
- **Parameters:** 2.35B in checkpoint (named 1.7B)
- **Architecture:** Audio encoder + Qwen3 LLM decoder
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** Re-decodes 2 s chunks with rollback; Coval time to first token 766 ms (hosted)
- **WER:** Open ASR mirror 6.15; Coval 2.4%; LibriSpeech streaming 1.95/4.51. Coval noisy-audio blog: hosted 'Qwen3 ASR Fast' 3.5% clean, 5.4% clipped, 3.5% phone codec
- **Languages:** 52 languages and dialects incl. French
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU, vLLM. No batching in streaming mode
- **Last commit / update:** Repo pushed 2026-06-26; HF 2026-01-30
- **Community activity:** Medium (★4.0k; 1.9M downloads)
- **Score breakdown:** 10 + 20 + 12 + 15 + 8 + 6 + 4 = 75
- **Strengths for us:** The most accurate and noise-robust open model in independent tests, incl. phone codecs and clipping. Apache. French.
- **Gaps / difficulties:** Interim words can change as chunks re-decode. Streaming cannot batch, so cost at 400 lines is high. Repo quiet since June.
- **What we could enhance:** Use as the second-pass or the final-transcript model. Fine-tune with LoRA on our calls. Rumble-2-Flash and orukqwen show the architecture distils well.

### STT #11. Parakeet-TDT-0.6B-v3 — **73**

- **Get it:** <https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3>
- **Parameters:** 627M
- **Architecture:** FastConformer + TDT decoder
- **Streaming:** Pseudo-streaming (NeMo buffered/chunked inference; not cache-aware)
- **First-token / chunk latency:** Chunk-dependent, not published
- **WER:** Open ASR mirror 6.95. Trelis Research on X: 'look good on benchmarks but are poor in practise'
- **Languages:** 25 European languages incl. French
- **License:** code: Apache-2.0; weights: CC-BY-4.0
- **Hardware:** GPU (very high RTFx: 14,320) or CPU via ONNX/sherpa
- **Last commit / update:** HF 2026-08-05
- **Community activity:** High (548k downloads)
- **Score breakdown:** 6 + 14 + 12 + 14 + 14 + 8 + 5 = 73
- **Strengths for us:** Very fast and cheap, with French. Huge community tooling (Handy, MLX, CoreML, GGUF).
- **Gaps / difficulties:** Not natively streaming. Real-world noisy accuracy is questioned.
- **What we could enhance:** Fine-tune on calls. Or swap for Nemotron, which is the streaming version of this family.

### STT #12. Parakeet-unified-en-0.6b — **73**

- **Get it:** <https://huggingface.co/nvidia/parakeet-unified-en-0.6b>
- **Parameters:** About 0.6B (not in HF metadata)
- **Architecture:** RNN-T, one model for offline and streaming
- **Streaming:** True streaming
- **First-token / chunk latency:** Minimum 160 ms
- **WER:** Card lists per-set WER at 1.12 s latency (average not copied here)
- **Languages:** English only
- **License:** code: Apache-2.0; weights: NVIDIA Open Model License
- **Hardware:** NVIDIA GPU
- **Last commit / update:** HF 2026-06-09
- **Community activity:** Medium (22k downloads)
- **Score breakdown:** 18 + 13 + 5 + 13 + 13 + 7 + 4 = 73
- **Strengths for us:** One checkpoint for live and post-call.
- **Gaps / difficulties:** English only; superseded by Nemotron streaming for live work.
- **What we could enhance:** Optional English post-call model.

### STT #13. Vosk (Kaldi) — **73**

- **Get it:** <https://github.com/alphacep/vosk-api>
- **Parameters:** 40 MB – 1.8 GB models
- **Architecture:** Kaldi online hybrid (TDNN + WFST)
- **Streaming:** True streaming
- **First-token / chunk latency:** Not published
- **WER:** 5.7% LibriSpeech; 29.8% on Vosk's own call-centre set
- **Languages:** 20+ incl. en-US, fr (no CA models)
- **License:** code: Apache-2.0; weights: Apache-2.0 (most models)
- **Hardware:** CPU, Raspberry Pi, Android
- **Last commit / update:** Pushed 2026-12-02; last release v0.3.50 Apr 2024
- **Community activity:** Medium (★15.3k, 604 open issues)
- **Score breakdown:** 18 + 3 + 10 + 15 + 14 + 10 + 3 = 73
- **Strengths for us:** Cheap CPU streaming; 8 kHz Kaldi models and recipes exist.
- **Gaps / difficulties:** 2026-uncompetitive accuracy, especially on calls.
- **What we could enhance:** Only as an offline emergency fallback.

### STT #14. Parakeet-Realtime-EOU-120M — **73**

- **Get it:** <https://huggingface.co/nvidia/parakeet_realtime_eou_120m-v1>
- **Parameters:** 120M
- **Architecture:** Cache-aware FastConformer + RNN-T, emits an <EOU> token
- **Streaming:** True streaming
- **First-token / chunk latency:** 80–160 ms (card)
- **WER:** 9.30 avg on OpenASR sets at 160 ms (card)
- **Languages:** English only
- **License:** code: Apache-2.0; weights: NVIDIA Open Model License
- **Hardware:** GPU (tiny)
- **Last commit / update:** HF 2025-12-03
- **Community activity:** Low-medium
- **Score breakdown:** 20 + 8 + 5 + 13 + 15 + 8 + 4 = 73
- **Strengths for us:** End-of-utterance detection built into the ASR, for snappy turn-taking.
- **Gaps / difficulties:** English only, middling WER.
- **What we could enhance:** Run beside the main STT purely as the English turn detector.

### STT #15. Moonshine v2 Streaming Tiny — **72**

- **Get it:** <https://huggingface.co/moonshine-ai/moonshine-streaming-tiny>
- **Parameters:** 44M (HF; marketed 34M)
- **Architecture:** Sliding-window streaming encoder-decoder
- **Streaming:** True streaming
- **First-token / chunk latency:** 50 ms on M3 (vendor)
- **WER:** Open ASR 12.0 (vendor)
- **Languages:** English (plus tiny es/de/ja/zh/vi/ar/tl variants)
- **License:** code: MIT; weights: MIT
- **Hardware:** CPU/MCU
- **Last commit / update:** HF 2026-02-10
- **Community activity:** High
- **Score breakdown:** 20 + 4 + 5 + 15 + 14 + 10 + 4 = 72
- **Strengths for us:** Smallest true-streaming model.
- **Gaps / difficulties:** Accuracy too low for agents.
- **What we could enhance:** Wake-word/barge-in detector only.

### STT #16. Kroko-ASR (Banafo) streaming Zipformer — **72**

- **Get it:** <https://huggingface.co/Banafo/Kroko-ASR>
- **Parameters:** Not published (small Zipformers)
- **Architecture:** Streaming Zipformer transducer (sherpa-onnx)
- **Streaming:** True streaming
- **First-token / chunk latency:** Not published
- **WER:** Not published for streaming; the offline XL-EN scores 6.59 on the Open ASR mirror
- **Languages:** en, fr, de, es, pt
- **License:** code: Engine open source; weights: Community models CC-BY-SA; better models commercial/OEM
- **Hardware:** CPU, mobile, WASM
- **Last commit / update:** HF 2025-10 (offline XL 2026-11-23)
- **Community activity:** Low-medium
- **Score breakdown:** 20 + 5 + 11 + 9 + 14 + 10 + 3 = 72
- **Strengths for us:** Ready-made French streaming model on CPU.
- **Gaps / difficulties:** Share-alike weights, unknown accuracy, small vendor.
- **What we could enhance:** Benchmark against Nemotron; consider buying the commercial models.

### STT #17. Parakeet-TDT-0.6B-v3 fine-tunes: Fluid Speech Pro — **71**

- **Get it:** <https://huggingface.co/FluidVoice-Labs/fluid-speech-pro>
- **Parameters:** 627M
- **Architecture:** FastConformer TDT (Parakeet v3 fine-tune)
- **Streaming:** Pseudo-streaming (chunked)
- **First-token / chunk latency:** Not published
- **WER:** Open ASR mirror 6.06; URGENT24 noisy 9.83 (card)
- **Languages:** 25 European incl. French
- **License:** code: n/a; weights: CC-BY-4.0: 'ready for commercial use'
- **Hardware:** GPU/CPU (ONNX, GGUF, CoreML builds)
- **Last commit / update:** HF 2026-11-13
- **Community activity:** Low (new)
- **Score breakdown:** 6 + 15 + 12 + 14 + 14 + 8 + 2 = 71
- **Strengths for us:** Best sub-1B open WER with French.
- **Gaps / difficulties:** Not natively streaming; new and small team.
- **What we could enhance:** Candidate post-call model.

### STT #18. Moondream Parakeet Ultra — **71**

- **Get it:** <https://huggingface.co/moondream/parakeet-ultra>
- **Parameters:** 627M
- **Architecture:** Parakeet TDT fine-tune
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** Not published
- **WER:** Open ASR mirror 5.80; 9 MUSAN noise conditions 5.82 (card)
- **Languages:** 25 European incl. French
- **License:** code: n/a; weights: CC-BY-4.0
- **Hardware:** GPU/CPU, MLX, CoreML, GGUF
- **Last commit / update:** HF 2026-09-23
- **Community activity:** Medium (many ports)
- **Score breakdown:** 6 + 15 + 12 + 14 + 14 + 8 + 2 = 71
- **Strengths for us:** Strong noise robustness claims; French.
- **Gaps / difficulties:** Not natively streaming.
- **What we could enhance:** As Fluid Speech Pro.

### STT #19. Granite Speech 5.0 470M TurboCTC (IBM) — **71**

- **Get it:** <https://huggingface.co/ibm-granite/granite-speech-5.0-470m-turboctc>
- **Parameters:** 473M
- **Architecture:** Conformer CTC encoder
- **Streaming:** Batch (CTC; streaming not documented)
- **First-token / chunk latency:** n/a (RTFx 21,435)
- **WER:** Open ASR mirror 7.41 (an -nc variant 6.98); card: 5.51 English (IBM's own avg)
- **Languages:** en, fr, de, es, pt, it, ja
- **License:** code: Apache-2.0; weights: Apache-2.0 (the '-nc' variant is non-commercial)
- **Hardware:** CPU/GPU, laptop-class
- **Last commit / update:** HF 2026-11-25
- **Community activity:** Medium-high
- **Score breakdown:** 4 + 13 + 12 + 15 + 15 + 8 + 4 = 71
- **Strengths for us:** Fastest multilingual model with French and Apache weights; card lists 8 kHz data among training sets.
- **Gaps / difficulties:** No streaming mode documented.
- **What we could enhance:** Chunk it behind a VAD for utterance-level transcripts; fine-tune with IBM's notebooks.

### STT #20. Deepgram Flux (commercial reference, not open source) — **70**

- **Get it:** <https://deepgram.com/pricing>
- **Parameters:** Not published
- **Architecture:** Proprietary conversational STT with built-in turn detection
- **Streaming:** True streaming
- **First-token / chunk latency:** Coval time to first token 475 ms
- **WER:** Coval: phone codec 7.9%, clipped 18.4%, clean 5.3%
- **Languages:** English (multilingual status not verified)
- **License:** code: n/a; weights: Commercial; self-host Enterprise only
- **Hardware:** Cloud
- **Last commit / update:** n/a
- **Community activity:** Commercial
- **Score breakdown:** 20 + 12 + 6 + 5 + 12 + 10 + 5 = 70
- **Strengths for us:** Best-in-class turn-taking (end-of-turn and eager end-of-turn events).
- **Gaps / difficulties:** Worst clipped-audio score in the Coval set. French not verified. Cost.
- **What we could enhance:** Bar for turn-taking; copy the design with Kyutai semantic VAD or Parakeet EOU.

### STT #21. Deepgram Nova-2 (commercial reference, not open source) — **69**

- **Get it:** <https://deepgram.com>
- **Parameters:** Not published
- **Architecture:** Proprietary
- **Streaming:** True streaming
- **First-token / chunk latency:** Coval 988 ms
- **WER:** Coval 7.4% overall; has a 'phonecall' variant
- **Languages:** Multilingual (en-CA/fr-CA for Nova-2 not verified)
- **License:** code: n/a; weights: Commercial
- **Hardware:** Cloud
- **Last commit / update:** n/a
- **Community activity:** Legacy commercial
- **Score breakdown:** 18 + 11 + 10 + 5 + 12 + 10 + 3 = 69
- **Strengths for us:** Phone-call variant.
- **Gaps / difficulties:** Older than Nova-3; not on current pricing page.
- **What we could enhance:** —

### STT #22. Rumble-2-Flash (Reson8) — **68**

- **Get it:** <https://huggingface.co/Reson8/Rumble-2-Flash>
- **Parameters:** 509M
- **Architecture:** Qwen3-ASR architecture, distilled from Rumble-2
- **Streaming:** Batch (live streaming reserved for paid Rumble-2)
- **First-token / chunk latency:** n/a (RTFx 6,338)
- **WER:** 6.60 on Open ASR (card); AppTek 302 h call-centre 7.86% vs Nemotron 3.5 Transcribe 7.78% (vendor claim); French 7.21 avg (card)
- **Languages:** 40+ incl. French
- **License:** code: n/a; weights: Apache-2.0
- **Hardware:** GPU, vLLM/Transformers
- **Last commit / update:** HF 2026-11-19
- **Community activity:** Low (new, ten-person startup)
- **Score breakdown:** 4 + 15 + 12 + 15 + 13 + 7 + 2 = 68
- **Strengths for us:** Small, Apache, call-centre claim, French.
- **Gaps / difficulties:** No streaming; vendor-only benchmarks; Trelis reports regressions in noisy conditions.
- **What we could enhance:** Post-call transcripts; try Qwen3-ASR's chunked streaming code on it (unverified).

### STT #23. Cohere Transcribe 2 (2B) / Nano (456M) (open-weight Apache-2.0; batch-only reference) — **68**

- **Get it:** <https://huggingface.co/CohereLabs/cohere-transcribe-2.0>
- **Parameters:** 2.15B / 456M
- **Architecture:** Encoder-decoder ASR
- **Streaming:** Batch-only (no native streaming)
- **First-token / chunk latency:** n/a (Nano RTFx 20,472)
- **WER:** Open ASR 4.39 (2B, #2 on mirror); Nano 5.22 (card, 7 public sets)
- **Languages:** 14 incl. French
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU (vLLM repos); Nano runs on consumer devices
- **Last commit / update:** HF 2026-12-07
- **Community activity:** High buzz on X this week
- **Score breakdown:** 4 + 18 + 12 + 15 + 9 + 7 + 3 = 68
- **Strengths for us:** Best Apache accuracy; French; keeps fillers; word timestamps.
- **Gaps / difficulties:** No streaming; two days old.
- **What we could enhance:** Default post-call / QA transcription model; utterance-level after VAD if ever needed live.

### STT #24. k2 / icefall (Next-gen Kaldi) — **67**

- **Get it:** <https://github.com/k2-fsa/icefall>
- **Parameters:** Recipe-dependent
- **Architecture:** Streaming Zipformer training recipes
- **Streaming:** True streaming (recipes)
- **First-token / chunk latency:** Recipe-dependent
- **WER:** Recipe-dependent
- **Languages:** Train your own
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU to train; CPU to serve via sherpa-onnx
- **Last commit / update:** Pushed 2026-12-07
- **Community activity:** Medium
- **Score breakdown:** 16 + 4 + 8 + 15 + 12 + 9 + 3 = 67
- **Strengths for us:** Proven path to a small streaming model trained on our own 8 kHz calls.
- **Gaps / difficulties:** Needs 100s of hours and ML staff.
- **What we could enhance:** Train an 8 kHz-native Zipformer if open models disappoint.

### STT #25. whisper.cpp — **64**

- **Get it:** <https://github.com/ggml-org/whisper.cpp>
- **Parameters:** Whisper sizes
- **Architecture:** Whisper in C/C++ (ggml)
- **Streaming:** Pseudo-streaming (stream example re-runs a sliding window)
- **First-token / chunk latency:** About 3 s window (typical)
- **WER:** As Whisper
- **Languages:** 99 incl. French
- **License:** code: MIT; weights: MIT
- **Hardware:** CPU, Metal, CUDA, Vulkan, WASM
- **Last commit / update:** Pushed 2026-12-08; v1.9.6
- **Community activity:** High (★56k)
- **Score breakdown:** 6 + 10 + 12 + 15 + 6 + 10 + 5 = 64
- **Strengths for us:** Runs anywhere incl. the Mac.
- **Gaps / difficulties:** Sliding-window latency; hallucinations on silence.
- **What we could enhance:** Mac dev only.

### STT #26. Granite Speech 5.0 2B (IBM) — **63**

- **Get it:** <https://huggingface.co/ibm-granite/granite-speech-5.0-2b>
- **Parameters:** 2.31B
- **Architecture:** Conformer encoder + Q-Former + Granite LLM
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** 5.06 English avg (IBM, Oct 2026)
- **Languages:** en, fr, de, es, pt, ja
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU; also llama.cpp, mlx-audio, ONNX, GGUF
- **Last commit / update:** HF 2026-11-25
- **Community activity:** Medium-high
- **Score breakdown:** 2 + 16 + 12 + 15 + 7 + 7 + 4 = 63
- **Strengths for us:** 2,000-term keyword biasing; French; runs on the Mac via mlx-audio.
- **Gaps / difficulties:** Not streaming.
- **What we could enhance:** Post-call QA transcripts with keyword lists.

### STT #27. WhisperLiveKit — **63**

- **Get it:** <https://github.com/QuentinFuxa/WhisperLiveKit>
- **Parameters:** Backend-dependent (Whisper/others)
- **Architecture:** SimulStreaming / LocalAgreement policies over Whisper; diarization
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** Not published (policy-dependent, typically >1 s)
- **WER:** Inherits the backend (e.g. large-v3-turbo 8.75)
- **Languages:** Whisper's 99 incl. French
- **License:** code: Apache-2.0; weights: MIT (Whisper)
- **Hardware:** GPU, or Mac via MLX-whisper
- **Last commit / update:** Pushed 2026-12-08; v0.2.28
- **Community activity:** High (★11.4k)
- **Score breakdown:** 8 + 11 + 12 + 14 + 6 + 7 + 5 = 63
- **Strengths for us:** The most active Whisper streaming server.
- **Gaps / difficulties:** Whisper hallucinations; >1 s latency; low concurrency.
- **What we could enhance:** Only for prototyping.

### STT #28. faster-whisper (CTranslate2) — **63**

- **Get it:** <https://github.com/SYSTRAN/faster-whisper>
- **Parameters:** Whisper sizes
- **Architecture:** Whisper on CTranslate2 (int8/fp16)
- **Streaming:** Batch (streaming only via wrappers)
- **First-token / chunk latency:** n/a
- **WER:** As Whisper
- **Languages:** 99 incl. French
- **License:** code: MIT; weights: MIT
- **Hardware:** CPU/GPU, int8
- **Last commit / update:** Pushed 2026-11-25; v1.2.1
- **Community activity:** High (★27.4k)
- **Score breakdown:** 3 + 11 + 12 + 15 + 9 + 8 + 5 = 63
- **Strengths for us:** Fast, mature Whisper runtime.
- **Gaps / difficulties:** Not streaming.
- **What we could enhance:** Backend for wrappers or post-call.

### STT #29. WhisperLive (Collabora) — **63**

- **Get it:** <https://github.com/collabora/WhisperLive>
- **Parameters:** Whisper sizes
- **Architecture:** Whisper server with VAD and segment updates (faster-whisper/TensorRT backends)
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** Not published
- **WER:** As backend
- **Languages:** 99
- **License:** code: MIT; weights: MIT
- **Hardware:** GPU
- **Last commit / update:** Pushed 2026-12-03; v0.11.0
- **Community activity:** Medium (★4.4k)
- **Score breakdown:** 8 + 11 + 12 + 15 + 6 + 7 + 4 = 63
- **Strengths for us:** TensorRT backend.
- **Gaps / difficulties:** Pseudo-streaming.
- **What we could enhance:** Prototype only.

### STT #30. Canary-1B-v2 — **63**

- **Get it:** <https://huggingface.co/nvidia/canary-1b-v2>
- **Parameters:** 979M
- **Architecture:** FastConformer encoder + Transformer decoder (AED)
- **Streaming:** Batch (chunked long-form)
- **First-token / chunk latency:** n/a
- **WER:** Open ASR mirror 8.43
- **Languages:** 25 European incl. French
- **License:** code: Apache-2.0; weights: CC-BY-4.0
- **Hardware:** GPU
- **Last commit / update:** HF 2026-08-31
- **Community activity:** Medium-high
- **Score breakdown:** 4 + 11 + 12 + 14 + 11 + 7 + 4 = 63
- **Strengths for us:** ASR + translation en↔fr.
- **Gaps / difficulties:** Batch.
- **What we could enhance:** Post-call en↔fr translation.

### STT #31. Canary-1B-flash — **63**

- **Get it:** <https://huggingface.co/nvidia/canary-1b-flash>
- **Parameters:** 811M
- **Architecture:** FastConformer AED
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** Not on current mirror
- **Languages:** en, de, es, fr
- **License:** code: Apache-2.0; weights: CC-BY-4.0
- **Hardware:** GPU
- **Last commit / update:** HF 2026-06-29
- **Community activity:** Medium
- **Score breakdown:** 4 + 11 + 12 + 14 + 12 + 7 + 3 = 63
- **Strengths for us:** Fast, French.
- **Gaps / difficulties:** Batch; superseded by v2.
- **What we could enhance:** —

### STT #32. SpeechBrain — **63**

- **Get it:** <https://github.com/speechbrain/speechbrain>
- **Parameters:** Recipe-dependent
- **Architecture:** Toolkit (streaming Conformer-transducer recipes)
- **Streaming:** True streaming (recipes)
- **First-token / chunk latency:** Recipe-dependent
- **WER:** Not published for telephony
- **Languages:** Train your own
- **License:** code: Apache-2.0; weights: Apache-2.0 (most)
- **Hardware:** Any
- **Last commit / update:** Pushed 2026-11-25; v1.1.2
- **Community activity:** Medium (★12k)
- **Score breakdown:** 14 + 4 + 8 + 15 + 10 + 8 + 4 = 63
- **Strengths for us:** Full training stack.
- **Gaps / difficulties:** No strong pretrained phone model.
- **What we could enhance:** Train our own if needed.

### STT #33. Kaldi (classic) — **62**

- **Get it:** <https://github.com/kaldi-asr/kaldi>
- **Parameters:** Recipe-dependent
- **Architecture:** HMM/TDNN + WFST
- **Streaming:** True streaming (online2)
- **First-token / chunk latency:** Recipe-dependent
- **WER:** n/a
- **Languages:** Train your own
- **License:** code: Apache-2.0; weights: n/a
- **Hardware:** CPU
- **Last commit / update:** Pushed 2025-09-22
- **Community activity:** Low
- **Score breakdown:** 16 + 3 + 6 + 15 + 12 + 9 + 1 = 62
- **Strengths for us:** 8 kHz telephony heritage (Switchboard/Fisher recipes).
- **Gaps / difficulties:** Legacy.
- **What we could enhance:** —

### STT #34. Granite Speech 4.0 1B / 4.1 2B (+plus, NAR) — **61**

- **Get it:** <https://huggingface.co/ibm-granite/granite-speech-4.1-2b>
- **Parameters:** 2.3B (4.0-1b checkpoint), 4.1-2b ~2B
- **Architecture:** Speech-LLM (and NAR editing variant)
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** Open ASR mirror: 4.1-2b 7.03, 4.1-2b-nar 7.16, 4.0-1b 7.69
- **Languages:** en, fr, de, es, pt, ja
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU; GGUF
- **Last commit / update:** HF 2026-12-05 (nar)
- **Community activity:** Medium
- **Score breakdown:** 2 + 13 + 12 + 15 + 8 + 7 + 4 = 61
- **Strengths for us:** 4.1-2b-plus adds speaker attribution for calls.
- **Gaps / difficulties:** Batch.
- **What we could enhance:** Post-call diarized transcripts.

### STT #35. Whisper large-v3-turbo — **60**

- **Get it:** <https://huggingface.co/openai/whisper-large-v3-turbo>
- **Parameters:** 809M
- **Architecture:** Encoder-decoder Transformer (4 decoder layers)
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** Open ASR mirror 8.75
- **Languages:** 99 incl. French
- **License:** code: MIT; weights: MIT
- **Hardware:** GPU ~6 GB est.; Mac via MLX
- **Last commit / update:** HF 2024-10-04
- **Community activity:** High (4.4M downloads)
- **Score breakdown:** 2 + 10 + 12 + 15 + 8 + 8 + 5 = 60
- **Strengths for us:** Ubiquitous.
- **Gaps / difficulties:** Batch; hallucinates.
- **What we could enhance:** —

### STT #36. Nemotron 3.5 Transcribe 30B-A4B — **59**

- **Get it:** <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B>
- **Parameters:** 33.7B total, ~4.3B active (MoE)
- **Architecture:** Speech-augmented LLM (SALM)
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** Open ASR mirror 6.13; call-centre 7.78 (per Reson8's runs)
- **Languages:** 40 incl. French (fr-CA for this model not verified)
- **License:** code: Apache-2.0; weights: OpenMDW-1.1
- **Hardware:** 1× H100 80 GB serving target
- **Last commit / update:** HF 2026-12-04
- **Community activity:** High
- **Score breakdown:** 2 + 18 + 12 + 14 + 5 + 3 + 5 = 59
- **Strengths for us:** Strong accuracy and call-centre number; commercial licence.
- **Gaps / difficulties:** Big; batch.
- **What we could enhance:** Gold-standard labeller for our fine-tuning data (pseudo-labels).

### STT #37. SimulStreaming (ÚFAL) — **58**

- **Get it:** <https://github.com/ufal/SimulStreaming>
- **Parameters:** Whisper large-v3
- **Architecture:** AlignAtt simultaneous policy over Whisper
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** Not published here
- **WER:** As Whisper
- **Languages:** 99
- **License:** code: MIT (GitHub) — a release tagged 'nc' exists; check; weights: MIT
- **Hardware:** GPU
- **Last commit / update:** Pushed 2026-11-29
- **Community activity:** Low-medium (★700)
- **Score breakdown:** 8 + 11 + 12 + 12 + 5 + 7 + 3 = 58
- **Strengths for us:** Lower latency than whisper_streaming.
- **Gaps / difficulties:** Licence tag ambiguity; Whisper limits.
- **What we could enhance:** —

### STT #38. Whisper large-v3 (openai/whisper) — **58**

- **Get it:** <https://github.com/openai/whisper>
- **Parameters:** 1.55B
- **Architecture:** Encoder-decoder Transformer
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** Open ASR mirror 8.24
- **Languages:** 99 incl. French
- **License:** code: MIT; weights: Apache-2.0 (HF card)
- **Hardware:** ~10 GB VRAM (README)
- **Last commit / update:** Pushed 2026-08-31
- **Community activity:** High (★114k), slow cadence
- **Score breakdown:** 2 + 11 + 12 + 15 + 6 + 7 + 5 = 58
- **Strengths for us:** Reference baseline.
- **Gaps / difficulties:** Batch; slow.
- **What we could enhance:** —

### STT #39. OWSM v4 / OWSM-CTC v4 1B (ESPnet) — **58**

- **Get it:** <https://huggingface.co/espnet/owsm_ctc_v4_1B> · <https://github.com/espnet/espnet>
- **Parameters:** ~1B
- **Architecture:** Whisper-style AED / CTC
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** Open ASR mirror 9.26 (CTC v4)
- **Languages:** Multilingual incl. French
- **License:** code: Apache-2.0; weights: CC-BY-4.0
- **Hardware:** GPU
- **Last commit / update:** ESPnet pushed 2026-12-09
- **Community activity:** Medium
- **Score breakdown:** 4 + 9 + 11 + 14 + 10 + 7 + 3 = 58
- **Strengths for us:** Fully open data.
- **Gaps / difficulties:** Behind on accuracy.
- **What we could enhance:** —

### STT #40. whisper_streaming (ÚFAL) — **58**

- **Get it:** <https://github.com/ufal/whisper_streaming>
- **Parameters:** Whisper sizes
- **Architecture:** LocalAgreement-2 policy over faster-whisper
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** About 3.3 s (paper)
- **WER:** As Whisper
- **Languages:** 99 incl. French
- **License:** code: MIT; weights: MIT
- **Hardware:** GPU
- **Last commit / update:** Pushed 2025-11-12
- **Community activity:** Low (superseded by SimulStreaming)
- **Score breakdown:** 6 + 11 + 12 + 15 + 5 + 7 + 2 = 58
- **Strengths for us:** Simple.
- **Gaps / difficulties:** Too slow for phone turns.
- **What we could enhance:** —

### STT #41. Multitalker Parakeet Streaming 0.6B — **57**

- **Get it:** <https://huggingface.co/nvidia/multitalker-parakeet-streaming-0.6b-v1>
- **Parameters:** 600M
- **Architecture:** Nemotron streaming + speaker kernels
- **Streaming:** True streaming
- **First-token / chunk latency:** As Nemotron
- **WER:** Not published here
- **Languages:** English
- **License:** code: Apache-2.0; weights: NVIDIA Open Model License
- **Hardware:** GPU; one instance per speaker
- **Last commit / update:** HF 2026-01-28
- **Community activity:** Low
- **Score breakdown:** 18 + 6 + 5 + 13 + 6 + 7 + 2 = 57
- **Strengths for us:** Overlapping-speaker ASR.
- **Gaps / difficulties:** Not needed: phone legs are one speaker per channel.
- **What we could enhance:** —

### STT #42. Fun-ASR-Nano-2512 (FunASR) — **56**

- **Get it:** <https://huggingface.co/FunAudioLLM/Fun-ASR-Nano-2512> · <https://github.com/modelscope/FunASR>
- **Parameters:** 800M (card)
- **Architecture:** Audio encoder + LLM
- **Streaming:** Batch (FunASR toolkit has separate streaming models)
- **First-token / chunk latency:** n/a
- **WER:** Open ASR mirror 8.54
- **Languages:** zh, en, ja, ko, yue, vi… (multilingual MLT-Nano separate)
- **License:** code: MIT (toolkit); weights: Apache-2.0
- **Hardware:** GPU; GGUF
- **Last commit / update:** FunASR pushed 2026-12-08; v1.4.29
- **Community activity:** High (★21.3k)
- **Score breakdown:** 4 + 10 + 5 + 15 + 10 + 8 + 4 = 56
- **Strengths for us:** Active toolkit with VAD and punctuation.
- **Gaps / difficulties:** Chinese-first; no French verified.
- **What we could enhance:** —

### STT #43. FunASR Paraformer-streaming — **56**

- **Get it:** <https://github.com/modelscope/FunASR>
- **Parameters:** ~220M
- **Architecture:** Streaming Paraformer (non-autoregressive)
- **Streaming:** True streaming
- **First-token / chunk latency:** 600 ms chunks (typical config)
- **WER:** n/a for English
- **Languages:** Chinese (+ some English)
- **License:** code: MIT; weights: FunASR Model License
- **Hardware:** CPU/GPU
- **Last commit / update:** Pushed 2026-12-08
- **Community activity:** High
- **Score breakdown:** 18 + 2 + 2 + 8 + 13 + 9 + 4 = 56
- **Strengths for us:** —
- **Gaps / difficulties:** Chinese.
- **What we could enhance:** —

### STT #44. distil-whisper large-v3.5 — **55**

- **Get it:** <https://huggingface.co/distil-whisper/distil-large-v3.5>
- **Parameters:** 756M
- **Architecture:** Distilled Whisper
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** Open ASR mirror 7.21
- **Languages:** English
- **License:** code: MIT; weights: MIT
- **Hardware:** GPU/CPU
- **Last commit / update:** Repo 2025-01-08; HF 2026-04-13
- **Community activity:** Low
- **Score breakdown:** 3 + 12 + 5 + 15 + 10 + 8 + 2 = 55
- **Strengths for us:** Cheap English Whisper.
- **Gaps / difficulties:** Batch, English only.
- **What we could enhance:** —

### STT #45. MOSS-Transcribe-Diarize — **55**

- **Get it:** <https://huggingface.co/OpenMOSS-Team/MOSS-Transcribe-Diarize>
- **Parameters:** 909M
- **Architecture:** Speech LLM with diarization
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** Open ASR mirror 6.91
- **Languages:** en, zh primary; 50+
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU
- **Last commit / update:** HF 2026-10-31
- **Community activity:** Medium
- **Score breakdown:** 0 + 13 + 10 + 15 + 7 + 7 + 3 = 55
- **Strengths for us:** Diarization in one pass.
- **Gaps / difficulties:** Batch.
- **What we could enhance:** Post-call.

### STT #46. WhisperX — **55**

- **Get it:** <https://github.com/m-bain/whisperX>
- **Parameters:** Whisper sizes
- **Architecture:** faster-whisper + wav2vec2 alignment + pyannote diarization
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** As Whisper
- **Languages:** 99
- **License:** code: BSD-2-Clause; weights: MIT (Whisper); pyannote models gated
- **Hardware:** GPU
- **Last commit / update:** Pushed 2026-11-21
- **Community activity:** High (★26.6k)
- **Score breakdown:** 1 + 11 + 12 + 14 + 6 + 7 + 4 = 55
- **Strengths for us:** Word timestamps and diarization.
- **Gaps / difficulties:** Batch.
- **What we could enhance:** Post-call only.

### STT #47. Voxtral Mini 3B (2507) — **54**

- **Get it:** <https://huggingface.co/mistralai/Voxtral-Mini-3B-2507>
- **Parameters:** 4.68B
- **Architecture:** Audio-LLM
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** Open ASR mirror 8.32
- **Languages:** 8 incl. French
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU ~10 GB est.
- **Last commit / update:** HF 2025-07-28
- **Community activity:** Medium
- **Score breakdown:** 0 + 12 + 12 + 15 + 5 + 6 + 4 = 54
- **Strengths for us:** Apache, French.
- **Gaps / difficulties:** Batch; superseded by Realtime.
- **What we could enhance:** —

### STT #48. Granite Speech 3.3 2B / 8B — **54**

- **Get it:** <https://huggingface.co/ibm-granite/granite-speech-3.3-2b>
- **Parameters:** 3.0B / 8.6B
- **Architecture:** Speech-LLM, two-pass
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** Not on current mirror
- **Languages:** en, fr, de, es, pt
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU
- **Last commit / update:** HF 2026-04
- **Community activity:** Superseded
- **Score breakdown:** 2 + 11 + 12 + 15 + 6 + 6 + 2 = 54
- **Strengths for us:** —
- **Gaps / difficulties:** Superseded by 5.0.
- **What we could enhance:** —

### STT #49. orukqwen-asr-1.7b — **54**

- **Get it:** <https://huggingface.co/oruk/orukqwen-asr-1.7b>
- **Parameters:** 2.04B
- **Architecture:** Qwen3-ASR fine-tune
- **Streaming:** Batch (Qwen3 pseudo-streaming may apply, unverified)
- **First-token / chunk latency:** n/a
- **WER:** Open ASR mirror 4.76 (#3)
- **Languages:** English
- **License:** code: n/a; weights: Apache-2.0
- **Hardware:** GPU
- **Last commit / update:** HF 2026-11-21
- **Community activity:** Low (individual)
- **Score breakdown:** 2 + 17 + 5 + 15 + 8 + 6 + 1 = 54
- **Strengths for us:** Top-3 WER, Apache.
- **Gaps / difficulties:** English only, unknown maintainer.
- **What we could enhance:** —

### STT #50. SenseVoice-Small — **51**

- **Get it:** <https://github.com/QwenAudio/SenseVoice>
- **Parameters:** 234M
- **Architecture:** Non-autoregressive encoder (CTC-style)
- **Streaming:** Batch (fast; VAD-chunked)
- **First-token / chunk latency:** n/a (70 ms per 10 s, vendor)
- **WER:** Not on mirror
- **Languages:** zh, yue, en, ja, ko. No French
- **License:** code: MIT; weights: FunASR Model License v1.1 (commercial with attribution)
- **Hardware:** CPU/GPU; llama.cpp runtime
- **Last commit / update:** Pushed 2026-12-08
- **Community activity:** Medium-high (★9.9k)
- **Score breakdown:** 4 + 7 + 5 + 8 + 14 + 9 + 4 = 51
- **Strengths for us:** Fast, emotion tags.
- **Gaps / difficulties:** No French.
- **What we could enhance:** —

### STT #51. wav2vec2 / XLS-R (Meta) — **51**

- **Get it:** <https://huggingface.co/facebook/wav2vec2-large-960h-lv60-self>
- **Parameters:** 95M–2B
- **Architecture:** Self-supervised encoder + CTC
- **Streaming:** Pseudo-streaming (chunked CTC)
- **First-token / chunk latency:** Chunk-dependent
- **WER:** Not on mirror
- **Languages:** English model; XLS-R base for French fine-tunes
- **License:** code: MIT (fairseq, archived); weights: Apache-2.0 (960h); XLS-R CC-BY-NC? check per checkpoint
- **Hardware:** CPU/GPU
- **Last commit / update:** fairseq archived (pushed 2025-09-30)
- **Community activity:** Dead upstream
- **Score breakdown:** 6 + 4 + 8 + 12 + 12 + 8 + 1 = 51
- **Strengths for us:** Base for 8 kHz fine-tuning research.
- **Gaps / difficulties:** Dated.
- **What we could enhance:** —

### STT #52. SOV-Transcribe-1 (Salesforce) — **49**

- **Get it:** <https://huggingface.co/salesforce-sovereign-intelligence/SOV-Transcribe-1>
- **Parameters:** 26.6B
- **Architecture:** Speech-augmented LLM
- **Streaming:** Batch ('non-streaming' per card)
- **First-token / chunk latency:** n/a
- **WER:** Open ASR mirror 5.44; #1 open-weight non-streaming on Artificial Analysis (card)
- **Languages:** en, fr, de, es, it, pt, nl
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** Multi-GPU est.
- **Last commit / update:** HF 2026-11-11
- **Community activity:** Low (new)
- **Score breakdown:** 0 + 16 + 12 + 15 + 2 + 2 + 2 = 49
- **Strengths for us:** Top AA open model; French.
- **Gaps / difficulties:** Huge, batch.
- **What we could enhance:** Pseudo-labelling.

### STT #53. Phi-4-multimodal-instruct — **48**

- **Get it:** <https://huggingface.co/microsoft/Phi-4-multimodal-instruct>
- **Parameters:** 5.57B
- **Architecture:** Multimodal LLM with speech LoRA
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** Not on current mirror
- **Languages:** Speech: en, zh, de, fr, it, ja, es, pt
- **License:** code: MIT; weights: MIT
- **Hardware:** GPU
- **Last commit / update:** HF 2025-12-10
- **Community activity:** Low
- **Score breakdown:** 0 + 10 + 12 + 15 + 4 + 5 + 2 = 48
- **Strengths for us:** MIT, French.
- **Gaps / difficulties:** Batch LLM.
- **What we could enhance:** —

### STT #54. Voxtral Small 24B — **47**

- **Get it:** <https://huggingface.co/mistralai/Voxtral-Small-24B-2507>
- **Parameters:** 24.3B
- **Architecture:** Audio-LLM
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** Open ASR mirror 7.44
- **Languages:** 8 incl. French
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** ≥55 GB GPU est.
- **Last commit / update:** HF 2025-12-20
- **Community activity:** Low
- **Score breakdown:** 0 + 13 + 12 + 15 + 2 + 2 + 3 = 47
- **Strengths for us:** —
- **Gaps / difficulties:** Huge, batch.
- **What we could enhance:** —

### STT #55. Ultravox v0.6 (speech-LLM) — **45**

- **Get it:** <https://github.com/fixie-ai/ultravox>
- **Parameters:** 687M adapter (+8B Llama backbone)
- **Architecture:** Audio-in LLM (no transcript output)
- **Streaming:** Streaming speech-in, text-out (not an ASR)
- **First-token / chunk latency:** Not published here
- **WER:** n/a
- **Languages:** 42
- **License:** code: MIT; weights: MIT adapter; Llama 3.1 licence on backbone
- **Hardware:** GPU
- **Last commit / update:** Pushed 2025-12-12
- **Community activity:** Low
- **Score breakdown:** 12 + 0 + 10 + 11 + 5 + 5 + 2 = 45
- **Strengths for us:** Skips ASR entirely.
- **Gaps / difficulties:** No transcripts for compliance; stale.
- **What we could enhance:** —

### STT #56. Ishiki-ASR-1.0 — **44**

- **Get it:** <https://huggingface.co/ishiki-labs/ishiki-asr-1.0>
- **Parameters:** 13.31B
- **Architecture:** 'Weight-space programmed' merge of Qwen3-ASR, Qwen3-Omni and Granite streams
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** Open ASR mirror 3.75 (#1)
- **Languages:** English
- **License:** code: n/a; weights: CC-BY-4.0
- **Hardware:** 24.8 GiB BF16, H100-class
- **Last commit / update:** HF 2026-11-22
- **Community activity:** Low (852 downloads)
- **Score breakdown:** 0 + 17 + 5 + 14 + 3 + 3 + 2 = 44
- **Strengths for us:** #1 WER.
- **Gaps / difficulties:** Huge, English, batch, unproven method.
- **What we could enhance:** —

### STT #57. FireRedASR — **42**

- **Get it:** <https://github.com/FireRedTeam/FireRedASR>
- **Parameters:** 1.1B AED / 8.3B LLM
- **Architecture:** AED and LLM variants
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** Not on mirror
- **Languages:** zh, en
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU
- **Last commit / update:** Pushed 2026-02-25
- **Community activity:** Low
- **Score breakdown:** 0 + 6 + 4 + 15 + 8 + 7 + 2 = 42
- **Strengths for us:** —
- **Gaps / difficulties:** Chinese focus.
- **What we could enhance:** —

### STT #58. Dolphin (DataoceanAI) — **40**

- **Get it:** <https://github.com/DataoceanAI/Dolphin>
- **Parameters:** Small/base
- **Architecture:** Whisper-style
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** n/a
- **Languages:** 40 Eastern languages
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU/CPU
- **Last commit / update:** Pushed 2026-06-11
- **Community activity:** Low
- **Score breakdown:** 0 + 3 + 2 + 15 + 10 + 8 + 2 = 40
- **Strengths for us:** —
- **Gaps / difficulties:** Wrong languages.
- **What we could enhance:** —

### STT #59. Gemma 3n / Gemma 4 E4B audio — **39**

- **Get it:** <https://huggingface.co/google/gemma-3n-E4B-it>
- **Parameters:** 7.85B (E4B)
- **Architecture:** Multimodal LLM
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** Open ASR mirror 13.2 (gemma-4-E4B-it)
- **Languages:** Multilingual
- **License:** code: Gemma terms; weights: Gemma licence (commercial with use policy; gated)
- **Hardware:** GPU/Mac
- **Last commit / update:** HF 2025-07-14
- **Community activity:** Medium
- **Score breakdown:** 0 + 6 + 10 + 9 + 4 + 7 + 3 = 39
- **Strengths for us:** —
- **Gaps / difficulties:** Weak ASR.
- **What we could enhance:** —

### STT #60. Step-Audio 2 mini — **35**

- **Get it:** <https://huggingface.co/stepfun-ai/Step-Audio-2-mini>
- **Parameters:** 8.3B
- **Architecture:** Audio LLM
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** Not on mirror
- **Languages:** en, zh
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU
- **Last commit / update:** Pushed 2026-03-16
- **Community activity:** Low
- **Score breakdown:** 0 + 7 + 4 + 15 + 3 + 4 + 2 = 35
- **Strengths for us:** —
- **Gaps / difficulties:** No French.
- **What we could enhance:** —

### STT #61. Kimi-Audio 7B — **30**

- **Get it:** <https://github.com/MoonshotAI/Kimi-Audio>
- **Parameters:** 9.77B
- **Architecture:** Audio LLM
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** n/a
- **Languages:** en, zh
- **License:** code: Not declared on GitHub; weights: MIT (HF)
- **Hardware:** GPU
- **Last commit / update:** Pushed 2025-06-21
- **Community activity:** Dead
- **Score breakdown:** 0 + 7 + 4 + 12 + 3 + 4 + 0 = 30
- **Strengths for us:** —
- **Gaps / difficulties:** Stale, no French.
- **What we could enhance:** —

### STT #62. VibeVoice-ASR 7B — **30** (capped: research-only use statement; raw 39)

- **Get it:** <https://huggingface.co/microsoft/VibeVoice-ASR>
- **Parameters:** 8.67B
- **Architecture:** LLM-based long-form ASR + diarization
- **Streaming:** Batch (one-hour single pass)
- **First-token / chunk latency:** n/a
- **WER:** Open ASR mirror 9.54
- **Languages:** 51
- **License:** code: MIT; weights: MIT, but README: research and development only
- **Hardware:** ~22 GB est.
- **Last commit / update:** HF 2026-01-27
- **Community activity:** Medium
- **Score breakdown:** 0 + 10 + 12 + 6 + 4 + 4 + 3 = 39 → capped at 30 (research-only use statement)
- **Strengths for us:** —
- **Gaps / difficulties:** Research-only; batch.
- **What we could enhance:** —

### STT #63. CrisperWhisper — **30** (capped: non-commercial weights; raw 34)

- **Get it:** <https://github.com/nyrahealth/CrisperWhisper>
- **Parameters:** 1.61B
- **Architecture:** Verbatim Whisper fine-tune
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** n/a
- **Languages:** en, de
- **License:** code: Not declared; weights: CC-BY-NC-4.0
- **Hardware:** GPU
- **Last commit / update:** Pushed 2026-11-11; v2.1.0
- **Community activity:** Low
- **Score breakdown:** 2 + 11 + 5 + 0 + 6 + 7 + 3 = 34 → capped at 30 (non-commercial weights)
- **Strengths for us:** Verbatim fillers.
- **Gaps / difficulties:** NC.
- **What we could enhance:** —

### STT #64. Canary-1B (original) — **30** (capped: non-commercial weights; raw 45)

- **Get it:** <https://huggingface.co/nvidia/canary-1b>
- **Parameters:** ~1B
- **Architecture:** FastConformer AED
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** n/a
- **Languages:** en, de, es, fr
- **License:** code: Apache-2.0; weights: CC-BY-NC-4.0
- **Hardware:** GPU
- **Last commit / update:** HF 2025-12-03
- **Community activity:** Superseded
- **Score breakdown:** 4 + 10 + 12 + 0 + 10 + 7 + 2 = 45 → capped at 30 (non-commercial weights)
- **Strengths for us:** —
- **Gaps / difficulties:** NC; use v2/flash.
- **What we could enhance:** —

### STT #65. Meta MMS-1b-all — **30** (capped: non-commercial weights; raw 36)

- **Get it:** <https://huggingface.co/facebook/mms-1b-all>
- **Parameters:** 965M
- **Architecture:** wav2vec2 + adapters, CTC
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **WER:** n/a
- **Languages:** 1,100+
- **License:** code: MIT; weights: CC-BY-NC-4.0
- **Hardware:** GPU
- **Last commit / update:** HF 2023
- **Community activity:** Dead
- **Score breakdown:** 4 + 5 + 10 + 0 + 10 + 7 + 0 = 36 → capped at 30 (non-commercial weights)
- **Strengths for us:** —
- **Gaps / difficulties:** NC.
- **What we could enhance:** —

### STT #66. SeamlessM4T v2 / SeamlessStreaming — **30** (capped: non-commercial weights; raw 42)

- **Get it:** <https://github.com/facebookresearch/seamless_communication>
- **Parameters:** 2.3B
- **Architecture:** Unified speech/text translation
- **Streaming:** Streaming variant exists (SeamlessStreaming)
- **First-token / chunk latency:** ~2 s (typical)
- **WER:** n/a
- **Languages:** ~100 incl. French
- **License:** code: Mixed (MIT/CC-BY-NC); weights: CC-BY-NC-4.0
- **Hardware:** GPU
- **Last commit / update:** Pushed 2026-12-07
- **Community activity:** Low
- **Score breakdown:** 12 + 7 + 12 + 0 + 5 + 5 + 1 = 42 → capped at 30 (non-commercial weights)
- **Strengths for us:** —
- **Gaps / difficulties:** NC.
- **What we could enhance:** —


## 6. TTS ranked list

Summary table. Components: L = latency/streaming, N = naturalness, V = fr-CA/en-CA voices or cloning, Lic = licence, C = concurrency, H = hardware, M = maturity. All models need downsampling to 8 kHz μ-law; none outputs 8 kHz natively. Piper's 16 kHz "low" voices are the closest.

| Rank | Model | Score | Streaming | Quality (AA Elo / other) | en-CA / fr-CA | License (code / weights) | Hardware | L/N/V/Lic/C/H/M |
|---|---|---|---|---|---|---|---|---|
| 1 | [Kyutai Pocket TTS](https://github.com/kyutai-labs/pocket-tts) | **86** | True | No Artificial Analysis Elo published | en, **fr**, de, pt, it, es, nl; voice cloning (so en-CA / fr-CA voices can be cloned from licensed speakers) | MIT / CC-BY-4.0; preset voices carry their own licences (kyutai/tts-voices) | CPU, 2 cores, ~6× real time on M4 MacBook Air; 450 MB RAM (234 MB int8) | 18/12/13/13/15/10/5 |
| 2 | [Zyphra ZONOS3-Mini](https://github.com/Zyphra/ZONOS3-Mini) | **86** | True | Zyphra composite of similarity and WER over 55 language subsets; no AA Elo yet | 43 languages incl. **French**; zero-shot cloning (no transcript needed) | MIT / Apache-2.0 | GPU (H100 benchmarks), CUDA/MLX/ggml/WebGPU; TensorFold Metal port with up to 16 concurrent streams (X … | 19/14/13/15/13/9/3 |
| 3 | [Kyutai TTS 1.6B en_fr (DSM)](https://huggingface.co/kyutai/tts-1.6b-en_fr) | **82** | True | Not published here | English + **French** | Apache-2.0 / MIT / CC-BY-4.0 | GPU; Rust server; MLX | 18/14/12/14/13/8/3 |
| 4 | [Gradium Phonon 31M (English)](https://huggingface.co/gradium/phonon-31m-en) | **81** | True | **AA open-weights Elo 1103 (#6)** | English only (French 40M model is non-commercial) | n/a / Apache-2.0 (31M-en only) | CPU, phone, browser; 64.5 MB q8 | 18/17/4/15/15/10/2 |
| 5 | [Qwen3-TTS (0.6B / 1.7B)](https://github.com/QwenLM/Qwen3-TTS) | **80** | True | Not on the AA open-weights top 20 | 10 incl. **French**; 3 s cloning; voice design | Apache-2.0 / Apache-2.0 | GPU (~2.3 / 4.8 GB est.); vLLM day-0 support | 18/14/13/15/10/7/3 |
| 6 | [NVIDIA Magpie-TTS Multilingual 357M](https://huggingface.co/nvidia/magpie_tts_multilingual_357m) | **80** | True | **AA open-weights Elo 1059 (#9)** | 12 incl. **French**; 5 fixed English-speaker voices across languages; not for cloning | Apache-2.0 (NeMo) / NVIDIA Open Model License: commercial OK | NVIDIA GPU (NIM, NeMo); NeMo-Speech.cpp GGUF runtime | 17/15/9/13/15/7/4 |
| 7 | [Kokoro-82M](https://github.com/hexgrad/kokoro) | **79** | Pseudo | **AA open-weights Elo 1058 (#10)** | English (US/UK) + one French voice (ff_siwis, grade B-, <11 h data) | Apache-2.0 / Apache-2.0 | CPU, ~0.4 GB est. | 15/15/6/15/15/10/3 |
| 8 | [Fun-CosyVoice3 0.5B (2512)](https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512) | **78** | True | CER/WER tables in card; no AA Elo | 9 incl. **French**; cloning | Apache-2.0 / Apache-2.0 | GPU | 18/13/12/15/10/7/3 |
| 9 | [Cartesia Sonic-3](https://cartesia.ai/pricing) *(commercial reference, not open source)* | **77** | True | n/a here | Multilingual incl. French; instant/pro cloning | n/a / Commercial (1 credit per character; plan-based) | Cloud (on-prem by enterprise deal) | 19/17/13/5/8/10/5 |
| 10 | [VoxCPM2](https://github.com/OpenBMB/VoxCPM) | **76** | True | Not on AA top 20 | 30 incl. **French**; voice design; cloning | Apache-2.0 / Apache-2.0 | ~8 GB VRAM | 15/15/13/15/8/6/4 |
| 11 | [ElevenLabs Flash v2.5](https://elevenlabs.io) *(commercial reference, not open source)* | **76** | True | n/a here | 32 incl. French; voice library + cloning | n/a / Commercial | Cloud | 19/17/13/5/7/10/5 |
| 12 | [Ming-3.0-tts (0.5B dense / tiny 7.9B MoE, 1.3B active)](https://github.com/inclusionAI/Ming-3.0-tts) | **75** | Streaming | **AA open-weights Elo 1175 (#4)** | zh, en, de, es, **fr**, ko, ja; cloning; voice design | MIT / MIT | GPU; vLLM-Omni branch | 12/19/12/15/8/6/3 |
| 13 | [Libra-TTS](https://huggingface.co/Ekam/Libra-TTS) | **75** | Streaming | 10-language avg WER 1.77 (card) | 16 incl. **French** (voice 'Nina') | Apache-2.0 / Apache-2.0 | MLX, CUDA (RTX 20+), ONNX; 2.0–2.4 GB | 12/13/12/15/12/10/1 |
| 14 | [Sherpa-ONNX TTS (VITS / Matcha / Kokoro / Piper runtime)](https://github.com/k2-fsa/sherpa-onnx) | **74** | Pseudo | n/a | Many incl. French (Piper/MMS voices) | Apache-2.0 / Per model | CPU/ARM | 14/9/9/12/15/10/5 |
| 15 | [Chatterbox (Multilingual V3 / Turbo 350M / Nano 110M)](https://github.com/resemble-ai/chatterbox) | **71** | Streaming | **AA Elo 1022 (#14)** | Multilingual V3 incl. **French**; Turbo/Nano English | MIT / MIT | GPU; Nano 3× RT on 8 CPU cores | 14/13/11/15/10/8/0 |
| 16 | [MeloTTS](https://github.com/myshell-ai/MeloTTS) | **70** | Pseudo | n/a | en (US/UK/AU/IN), **fr**, es, zh, ja, ko | MIT / MIT | CPU | 12/8/10/15/14/10/1 |
| 17 | [Deepgram Aura-2](https://deepgram.com/pricing) *(commercial reference, not open source)* | **70** | True | n/a here | Aura-2: 7 languages (French not verified); Deepgram Flux TTS (Oct 2026): 41 languages | n/a / Commercial | Cloud; Enterprise self-host | 18/13/9/5/10/10/5 |
| 18 | [MOSS-TTS-Nano](https://github.com/OpenMOSS/MOSS-TTS-Nano) | **69** | True | n/a | Multilingual incl. **French** | Apache-2.0 file, but README says not … / Apache-2.0 (HF) | CPU, ONNX | 15/10/11/6/14/10/3 |
| 19 | [NeuTTS Air / Nano (incl. Nano-French) / 2e](https://github.com/neuphonic/neutts) | **68** | Streaming | n/a | Air/2e English; Nano French/Spanish/German variants | Apache-2.0 / Air & 2e Apache-2.0; Nano family 'other' licence (not verified) | CPU, GGUF q4/q8 | 13/11/9/10/12/10/3 |
| 20 | [Supertonic 2](https://huggingface.co/Supertone/supertonic-2) | **68** | Pseudo | n/a | en, ko, es, pt, **fr** | MIT / OpenRAIL-M (use restrictions) | CPU/WebGPU | 14/9/10/10/15/10/0 |
| 21 | [Matcha-TTS](https://github.com/shivammehta25/Matcha-TTS) | **68** | Pseudo | n/a | Train your own (LJSpeech/VCTK) | MIT / MIT (dataset licences apply) | CPU/GPU | 12/8/6/15/14/10/3 |
| 22 | [OpenVoice v2](https://github.com/myshell-ai/OpenVoice) | **66** | Pseudo | **AA Elo 955 (#16)** | en, es, **fr**, zh, ja, ko | MIT / MIT | CPU/GPU | 10/9/11/15/11/9/1 |
| 23 | [Piper (OHF-Voice/piper1-gpl)](https://github.com/OHF-Voice/piper1-gpl) | **65** | Pseudo | n/a | Many; French = **fr_FR only** (no fr_CA folder on HF), en_US/en_GB | GPL-3.0 / Per voice (dataset licences vary) | CPU; 16/22 kHz output | 14/6/9/7/15/10/4 |
| 24 | [Maya1](https://huggingface.co/maya-research/maya1) | **64** | True | **AA Elo 1048 (#11)** | English | n/a / Apache-2.0 (component notes in card) | GPU | 14/15/5/14/7/6/3 |
| 25 | [Zonos v0.1](https://github.com/Zyphra/Zonos) | **62** | Pseudo | AA Elo 1000 (anchor, #15) | en, ja, zh, **fr**, de | Apache-2.0 / Apache-2.0 | GPU 6 GB+ | 10/12/11/15/7/6/1 |
| 26 | [Orpheus 3B (+ French research release)](https://github.com/canopyai/Orpheus-TTS) | **61** | True | n/a | English; French research model | Apache-2.0 / Apache-2.0 on HF (Llama 3.2 base terms apply) | GPU | 15/13/8/11/7/6/1 |
| 27 | [GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) | **61** | Pseudo | n/a | zh, en, ja, ko, yue (no French) | MIT / MIT | GPU/CPU | 10/12/4/15/8/8/4 |
| 28 | [Dia / Dia2](https://github.com/nari-labs/dia2) | **60** | Dia2 | n/a | English | Apache-2.0 / Apache-2.0 | GPU | 14/12/4/15/7/6/2 |
| 29 | [StyleTTS 2](https://github.com/yl4579/StyleTTS2) | **60** | Pseudo | AA Elo 886 (#19) | English | MIT / Pretrained weights require disclosure of synthetic speech | GPU/CPU | 12/9/4/12/13/9/1 |
| 30 | [Kani-TTS 370M](https://github.com/nineninesix-ai/kani-tts) | **56** | Pseudo | n/a | en, de, zh, ko, ar, es (no French) | Apache-2.0 (badge) / LFM 1.0 licence (HF metadata) — conflicts with badge | GPU | 13/10/4/7/11/9/2 |
| 31 | [Sesame CSM-1B](https://github.com/SesameAILabs/csm) | **52** | Pseudo | n/a | English | Apache-2.0 / Apache-2.0 | GPU | 10/13/4/12/6/6/1 |
| 32 | [Parler-TTS](https://github.com/huggingface/parler-tts) | **52** | Pseudo | n/a | English | Apache-2.0 / Apache-2.0 | GPU | 9/9/3/15/8/7/1 |
| 33 | [Step-Audio-EditX](https://huggingface.co/stepfun-ai/Step-Audio-EditX) | **46** | Batch | **AA Elo 1099 (#7)** | en, zh (+ dialects) | Apache-2.0 (Step-Audio repos) / Not declared on HF | 12–16 GB GPU; AWQ 6–8 GB | 6/16/5/8/4/5/2 |
| 34 | [IndexTTS-2](https://github.com/index-tts/index-tts) | **45** | Batch | n/a | en, zh | bilibili licence / bilibili licence (separate licence for very large companies) | GPU | 6/15/4/5/6/6/3 |
| 35 | [Bark](https://github.com/suno-ai/bark) | **42** | Batch | n/a | 13 incl. French | MIT / MIT | GPU | 3/7/9/15/3/5/0 |
| 36 | [Tortoise TTS](https://github.com/neonbjb/tortoise-tts) | **36** | Batch | n/a | English | Apache-2.0 / Apache-2.0 | GPU | 1/10/3/15/2/5/0 |
| 37 | [Voxtral TTS 4B (2603)](https://huggingface.co/mistralai/Voxtral-4B-TTS-2603) | **30** (capped: non-commercial weights; raw 66) | True | **AA Elo 1096 (#8)** | 9 incl. **French** | n/a / **CC-BY-NC-4.0** | ≥16 GB GPU | 19/16/12/0/10/6/3 |
| 38 | [Fish Audio Drama 3](https://github.com/fishaudio/fish-speech) | **30** (capped: restricted / research weights; raw 69) | True | **AA open-weights Elo 1279 (#1)** | 83 incl. French | Fish Audio licence (repo) / Fish Audio research/community licence (HF tag 'fish-audio-research-license'; commercial … | ~52 GB est.; H200 | 18/20/12/2/9/3/5 |
| 39 | [Breeze TTS 2](https://huggingface.co/BreezeBlue/Breeze-TTS-2) | **30** (capped: non-commercial weights; raw 56) | True | **AA Elo 1227 (#3)** | English, Chinese | Apache-2.0 / Research and non-commercial only | GPU | 16/19/4/0/8/6/3 |
| 40 | [Fish Audio S2 Pro / OpenAudio S1 Mini](https://huggingface.co/fishaudio/s2-pro) | **30** (capped: non-commercial weights; raw 63) | Streaming | AA Elo 1103 (#5) / 1043 (#12) | 80+ incl. French | Fish licence / S2 Pro research licence; S1 Mini CC-BY-NC-SA | GPU | 16/17/12/0/8/6/4 |
| 41 | [Higgs Audio v3 TTS 4B / v2](https://github.com/boson-ai/higgs-audio) | **30** (capped: non-commercial weights; raw 54) | Streaming | AA Elo 1032 (#13, v3) | 100+ incl. French | Apache-2.0 (repo) / v3: Boson research & non-commercial licence; v2: Boson community licence | GPU | 14/14/12/0/6/5/3 |
| 42 | [OmniVoice / ZipVoice (k2-fsa)](https://github.com/k2-fsa/OmniVoice) | **30** (capped: non-commercial weights; raw 57) | Batch | n/a | 600+ incl. French | Apache-2.0 / **CC-BY-NC** (Emilia data) | GPU | 8/14/12/0/12/7/4 |
| 43 | [F5-TTS / E2-TTS](https://github.com/SWivid/F5-TTS) | **30** (capped: non-commercial weights; raw 54) | Pseudo | n/a | en, zh (community fr fine-tunes) | MIT / **CC-BY-NC-4.0** | GPU | 10/14/9/0/9/7/5 |
| 44 | [Phonon 40M French / multilingual](https://huggingface.co/gradium/phonon-40m-fr) | **30** (capped: non-commercial weights; raw 71) | True | n/a | **French**; multilingual en/fr/de/es/pt | n/a / **CC-BY-NC-4.0** | CPU | 18/14/12/0/15/10/2 |
| 45 | [Spark-TTS 0.5B](https://github.com/SparkAudio/Spark-TTS) | **30** (capped: non-commercial weights; raw 37) | Batch | n/a | en, zh | Apache-2.0 / CC-BY-NC-SA-4.0 | GPU | 6/12/4/0/8/7/0 |
| 46 | [Coqui XTTS-v2 (idiap fork)](https://github.com/idiap/coqui-ai-TTS) | **30** (capped: non-commercial weights; raw 56) | True | AA Elo 915 (#18) | 17 incl. French | MPL-2.0 / **Coqui Public Model Licence (non-commercial)**; Coqui is defunct, so no commercial … | GPU | 16/9/12/0/8/7/4 |
| 47 | [MaskGCT (Amphion)](https://github.com/open-mmlab/Amphion) | **30** (capped: non-commercial weights; raw 38) | Batch | n/a | en, zh, ko, ja, fr, de | MIT / CC-BY-NC-4.0 | GPU | 3/13/11/0/4/5/2 |
| 48 | [Llasa 1B / 3B](https://huggingface.co/HKUSTAudio/Llasa-1B) | **30** (capped: non-commercial weights; raw 38) | Pseudo | n/a | en, zh | n/a / CC-BY-NC-4.0 | GPU | 8/12/4/0/6/6/2 |
| 49 | [VibeVoice TTS (1.5B / Realtime-0.5B)](https://github.com/microsoft/VibeVoice) | **30** (capped: research-only; raw 42) | Realtime-0.5B | AA Elo 954 (1.5B) | English | MIT (TTS code removed from repo) / MIT, but research-only; card prohibits telephone 'live deep-fake' uses | GPU | 14/10/4/0/7/6/1 |
| 50 | [MARS5](https://github.com/Camb-ai/MARS5-TTS) | **28** | Batch | n/a | English | AGPL-3.0 / AGPL-3.0 | GPU | 3/9/3/5/3/5/0 |

### TTS detail entries (rank order)

### TTS #1. Kyutai Pocket TTS — **86**

- **Get it:** <https://github.com/kyutai-labs/pocket-tts> · <https://huggingface.co/kyutai/pocket-tts>
- **Parameters:** 100M (plus 18M/7M/2M English minis, Oct 2026)
- **Architecture:** Streaming LM over Mimi latents, consistency/LSD sampler head
- **Streaming:** True streaming
- **First-token / chunk latency:** ~200 ms to first audio chunk on CPU (README)
- **Quality (MOS / Elo / arena):** No Artificial Analysis Elo published
- **Languages:** en, **fr**, de, pt, it, es, nl; voice cloning (so en-CA / fr-CA voices can be cloned from licensed speakers)
- **License:** code: MIT; weights: CC-BY-4.0; preset voices carry their own licences (kyutai/tts-voices)
- **Hardware:** CPU, 2 cores, ~6× real time on M4 MacBook Air; 450 MB RAM (234 MB int8)
- **Last commit / update:** Pushed 2026-12-06; v4.0.1 2026-10-21
- **Community activity:** High (★10.6k, 2.3k HF likes)
- **Score breakdown:** 18 + 12 + 13 + 13 + 15 + 10 + 5 = 86
- **Strengths for us:** Runs on plain CPUs, so 400 lines scale out on cheap servers or the Mac. Streams, clones, and has French. Very active.
- **Gaps / difficulties:** No published naturalness Elo. Output 24 kHz must be downsampled to 8 kHz μ-law. Québécois prosody untested; cloned voice quality depends on the reference.
- **What we could enhance:** Record a consenting Québécois and an en-CA voice actor (30–60 s references, or fine-tune with Kyutai's training README). Use the reward-fine-tuned variants. int8. Batch several streams per process.

### TTS #2. Zyphra ZONOS3-Mini — **86**

- **Get it:** <https://github.com/Zyphra/ZONOS3-Mini> · <https://huggingface.co/Zyphra/ZONOS3-Mini>
- **Parameters:** 800M MoE total, ~100M active (card); 886M LM checkpoint
- **Architecture:** Sparse MoE LM (Gated DeltaNet + global attention) over a codec
- **Streaming:** True streaming (44.1 kHz PCM via SGLang-Omni)
- **First-token / chunk latency:** 80 ms median time to first audio at 8 concurrent requests on one H100 (vendor)
- **Quality (MOS / Elo / arena):** Zyphra composite of similarity and WER over 55 language subsets; no AA Elo yet
- **Languages:** 43 languages incl. **French**; zero-shot cloning (no transcript needed)
- **License:** code: MIT; weights: Apache-2.0
- **Hardware:** GPU (H100 benchmarks), CUDA/MLX/ggml/WebGPU; TensorFold Metal port with up to 16 concurrent streams (X, 2026-12-08)
- **Last commit / update:** Pushed 2026-12-07
- **Community activity:** Medium (★414 but fast-moving ports; 360k HF downloads)
- **Score breakdown:** 19 + 14 + 13 + 15 + 13 + 9 + 3 = 86
- **Strengths for us:** Lowest published open time to first audio. Apache weights. French and cloning. Speaking-rate and loudness controls.
- **Gaps / difficulties:** One month old. No independent Elo. Peak throughput per GPU not captured here.
- **What we could enhance:** Clone the en-CA and fr-CA voices. Benchmark streams per L40S/H100 in SGLang-Omni. FP8. Use the Metal build for the Mac pilot.

### TTS #3. Kyutai TTS 1.6B en_fr (DSM) — **82**

- **Get it:** <https://huggingface.co/kyutai/tts-1.6b-en_fr> · <https://github.com/kyutai-labs/delayed-streams-modeling>
- **Parameters:** ~1.6B
- **Architecture:** Delayed Streams Modeling, text-in streaming
- **Streaming:** True streaming (text in and audio out)
- **First-token / chunk latency:** Not stated in the card
- **Quality (MOS / Elo / arena):** Not published here
- **Languages:** English + **French**
- **License:** code: Apache-2.0 / MIT; weights: CC-BY-4.0
- **Hardware:** GPU; Rust server; MLX
- **Last commit / update:** HF 2025-09-11; repo 2026-01-26
- **Community activity:** Medium-low
- **Score breakdown:** 18 + 14 + 12 + 14 + 13 + 8 + 3 = 82
- **Strengths for us:** Starts speaking while the LLM is still writing. Pairs with Kyutai STT on the same server.
- **Gaps / difficulties:** Custom voice cloning model not released (preset voices only, unverified). Quiet repo.
- **What we could enhance:** Use the same Rust server for STT and TTS on one GPU pool.

### TTS #4. Gradium Phonon 31M (English) — **81**

- **Get it:** <https://huggingface.co/gradium/phonon-31m-en>
- **Parameters:** 31M (41M with decoder)
- **Architecture:** Small streaming LM over Kyutai's Mimi codec
- **Streaming:** True streaming
- **First-token / chunk latency:** Not published here
- **Quality (MOS / Elo / arena):** **AA open-weights Elo 1103 (#6)**
- **Languages:** English only (French 40M model is non-commercial)
- **License:** code: n/a; weights: Apache-2.0 (31M-en only)
- **Hardware:** CPU, phone, browser; 64.5 MB q8
- **Last commit / update:** HF 2026-12-08
- **Community activity:** High buzz (431k downloads)
- **Score breakdown:** 18 + 17 + 4 + 15 + 15 + 10 + 2 = 81
- **Strengths for us:** Best quality per byte; Apache; CPU.
- **Gaps / difficulties:** English only; French variant NC.
- **What we could enhance:** Use for en-CA lines on CPU; ask Gradium for a commercial fr licence.

### TTS #5. Qwen3-TTS (0.6B / 1.7B) — **80**

- **Get it:** <https://github.com/QwenLM/Qwen3-TTS>
- **Parameters:** 915M / 1.93B in checkpoint
- **Architecture:** Dual-track LM over a 12 Hz tokenizer
- **Streaming:** True streaming
- **First-token / chunk latency:** First packet ~97 ms (vendor)
- **Quality (MOS / Elo / arena):** Not on the AA open-weights top 20
- **Languages:** 10 incl. **French**; 3 s cloning; voice design
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU (~2.3 / 4.8 GB est.); vLLM day-0 support
- **Last commit / update:** Pushed 2026-03-17
- **Community activity:** Medium (★15k; 4.3M downloads of 1.7B)
- **Score breakdown:** 18 + 14 + 13 + 15 + 10 + 7 + 3 = 80
- **Strengths for us:** Fast streaming, Apache, French, cloning, vLLM.
- **Gaps / difficulties:** Repo quiet since March. GPU needed.
- **What we could enhance:** LoRA fine-tune on a Québécois voice dataset. Batch through vLLM.

### TTS #6. NVIDIA Magpie-TTS Multilingual 357M — **80**

- **Get it:** <https://huggingface.co/nvidia/magpie_tts_multilingual_357m>
- **Parameters:** 357M (card badge 364M)
- **Architecture:** Encoder-decoder TTS over NanoCodec
- **Streaming:** True streaming via NIM/Riva (vendor)
- **First-token / chunk latency:** 'Sub-50 ms first audio' appears only in an X reply, not verified
- **Quality (MOS / Elo / arena):** **AA open-weights Elo 1059 (#9)**
- **Languages:** 12 incl. **French**; 5 fixed English-speaker voices across languages; not for cloning
- **License:** code: Apache-2.0 (NeMo); weights: NVIDIA Open Model License: commercial OK
- **Hardware:** NVIDIA GPU (NIM, NeMo); NeMo-Speech.cpp GGUF runtime
- **Last commit / update:** HF 2026-10-15
- **Community activity:** Medium
- **Score breakdown:** 17 + 15 + 9 + 13 + 15 + 7 + 4 = 80
- **Strengths for us:** Same vendor and serving stack as Nemotron STT (Riva/NIM), commercial licence, French.
- **Gaps / difficulties:** Its French is spoken by English speaker voices, so expect an accent risk. No cloning.
- **What we could enhance:** Fine-tune a Québécois speaker in NeMo (needs 10+ h studio data est.).

### TTS #7. Kokoro-82M — **79**

- **Get it:** <https://github.com/hexgrad/kokoro> · <https://huggingface.co/hexgrad/Kokoro-82M>
- **Parameters:** 82M
- **Architecture:** StyleTTS2-style decoder + iSTFTNet
- **Streaming:** Pseudo-streaming (sentence chunks; very fast)
- **First-token / chunk latency:** Not published (sub-real-time on CPU)
- **Quality (MOS / Elo / arena):** **AA open-weights Elo 1058 (#10)**
- **Languages:** English (US/UK) + one French voice (ff_siwis, grade B-, <11 h data)
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** CPU, ~0.4 GB est.
- **Last commit / update:** Pushed 2025-08-06
- **Community activity:** Medium (★10.7k; 13.8M downloads)
- **Score breakdown:** 15 + 15 + 6 + 15 + 15 + 10 + 3 = 79
- **Strengths for us:** Cheapest good English voice.
- **Gaps / difficulties:** Single weak French voice, no cloning, quiet repo.
- **What we could enhance:** Train a new Québécois voice (community training forks exist).

### TTS #8. Fun-CosyVoice3 0.5B (2512) — **78**

- **Get it:** <https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512> · <https://github.com/FunAudioLLM/CosyVoice>
- **Parameters:** ~0.5B
- **Architecture:** LLM + flow-matching, bi-streaming
- **Streaming:** True streaming (text-in and audio-out)
- **First-token / chunk latency:** As low as 150 ms (vendor)
- **Quality (MOS / Elo / arena):** CER/WER tables in card; no AA Elo
- **Languages:** 9 incl. **French**; cloning
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU
- **Last commit / update:** Repo pushed 2026-05-25
- **Community activity:** Medium (★24.7k)
- **Score breakdown:** 18 + 13 + 12 + 15 + 10 + 7 + 3 = 78
- **Strengths for us:** Mature streaming cloner with French, Apache.
- **Gaps / difficulties:** Chinese-first; quiet since May.
- **What we could enhance:** TensorRT-LLM path in repo; fine-tune on French.

### TTS #9. Cartesia Sonic-3 (commercial reference, not open source) — **77**

- **Get it:** <https://cartesia.ai/pricing>
- **Parameters:** n/a
- **Architecture:** Proprietary (state-space)
- **Streaming:** True streaming
- **First-token / chunk latency:** 90 ms time to first audio (vendor)
- **Quality (MOS / Elo / arena):** n/a here
- **Languages:** Multilingual incl. French; instant/pro cloning
- **License:** code: n/a; weights: Commercial (1 credit per character; plan-based)
- **Hardware:** Cloud (on-prem by enterprise deal)
- **Last commit / update:** n/a
- **Community activity:** Commercial
- **Score breakdown:** 19 + 17 + 13 + 5 + 8 + 10 + 5 = 77
- **Strengths for us:** Fastest commercial TTFA.
- **Gaps / difficulties:** Per-character cost.
- **What we could enhance:** —

### TTS #10. VoxCPM2 — **76**

- **Get it:** <https://github.com/OpenBMB/VoxCPM> · <https://huggingface.co/openbmb/VoxCPM2>
- **Parameters:** 2.29B
- **Architecture:** Tokenizer-free diffusion-autoregressive
- **Streaming:** True streaming
- **First-token / chunk latency:** RTF ~0.30 on RTX 4090, ~0.13 with Nano-vLLM (vendor)
- **Quality (MOS / Elo / arena):** Not on AA top 20
- **Languages:** 30 incl. **French**; voice design; cloning
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** ~8 GB VRAM
- **Last commit / update:** Pushed 2026-11-09
- **Community activity:** High (★43.8k)
- **Score breakdown:** 15 + 15 + 13 + 15 + 8 + 6 + 4 = 76
- **Strengths for us:** Apache, French, voice design.
- **Gaps / difficulties:** 2B, GPU-heavy, 48 kHz (wasted on 8 kHz lines).
- **What we could enhance:** Nano-vLLM; drop to 16 kHz output.

### TTS #11. ElevenLabs Flash v2.5 (commercial reference, not open source) — **76**

- **Get it:** <https://elevenlabs.io>
- **Parameters:** n/a
- **Architecture:** Proprietary
- **Streaming:** True streaming
- **First-token / chunk latency:** Coval median 191 ms, P95 255 ms time to first audio
- **Quality (MOS / Elo / arena):** n/a here
- **Languages:** 32 incl. French; voice library + cloning
- **License:** code: n/a; weights: Commercial
- **Hardware:** Cloud
- **Last commit / update:** n/a
- **Community activity:** Commercial
- **Score breakdown:** 19 + 17 + 13 + 5 + 7 + 10 + 5 = 76
- **Strengths for us:** Quality, voice library.
- **Gaps / difficulties:** $40–50 per 1M characters.
- **What we could enhance:** —

### TTS #12. Ming-3.0-tts (0.5B dense / tiny 7.9B MoE, 1.3B active) — **75**

- **Get it:** <https://github.com/inclusionAI/Ming-3.0-tts>
- **Parameters:** 0.5B / 7.9B MoE (1.3B active)
- **Architecture:** LM + DiT patch head over audio tokenizer
- **Streaming:** Streaming not verified
- **First-token / chunk latency:** Not published
- **Quality (MOS / Elo / arena):** **AA open-weights Elo 1175 (#4)**
- **Languages:** zh, en, de, es, **fr**, ko, ja; cloning; voice design
- **License:** code: MIT; weights: MIT
- **Hardware:** GPU; vLLM-Omni branch
- **Last commit / update:** Pushed 2026-11-19
- **Community activity:** Medium (★710)
- **Score breakdown:** 12 + 19 + 12 + 15 + 8 + 6 + 3 = 75
- **Strengths for us:** Highest-ranked commercially usable open TTS on AA.
- **Gaps / difficulties:** Streaming and latency unverified.
- **What we could enhance:** Test vLLM-Omni streaming; clone fr-CA.

### TTS #13. Libra-TTS — **75**

- **Get it:** <https://huggingface.co/Ekam/Libra-TTS>
- **Parameters:** 307M
- **Architecture:** Distilled LM TTS (from a 1.9B teacher), GRPO-tuned
- **Streaming:** Streaming not stated (sentence-at-a-time 8.7× RT)
- **First-token / chunk latency:** Not published
- **Quality (MOS / Elo / arena):** 10-language avg WER 1.77 (card)
- **Languages:** 16 incl. **French** (voice 'Nina')
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** MLX, CUDA (RTX 20+), ONNX; 2.0–2.4 GB
- **Last commit / update:** HF 2026-11-28
- **Community activity:** Low (3 weeks old)
- **Score breakdown:** 12 + 13 + 12 + 15 + 12 + 10 + 1 = 75
- **Strengths for us:** Apache, French, runs on the Mac.
- **Gaps / difficulties:** New; streaming unverified.
- **What we could enhance:** Watch.

### TTS #14. Sherpa-ONNX TTS (VITS / Matcha / Kokoro / Piper runtime) — **74**

- **Get it:** <https://github.com/k2-fsa/sherpa-onnx>
- **Parameters:** Model-dependent
- **Architecture:** ONNX runtime
- **Streaming:** Pseudo-streaming (sentence callbacks)
- **First-token / chunk latency:** Model-dependent
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** Many incl. French (Piper/MMS voices)
- **License:** code: Apache-2.0; weights: Per model
- **Hardware:** CPU/ARM
- **Last commit / update:** Pushed 2026-12-09
- **Community activity:** High
- **Score breakdown:** 14 + 9 + 9 + 12 + 15 + 10 + 5 = 74
- **Strengths for us:** One runtime for STT and TTS on CPU.
- **Gaps / difficulties:** Only as good as the voices.
- **What we could enhance:** —

### TTS #15. Chatterbox (Multilingual V3 / Turbo 350M / Nano 110M) — **71**

- **Get it:** <https://github.com/resemble-ai/chatterbox>
- **Parameters:** 0.5B / 350M / 110M
- **Architecture:** LLM + flow-matching
- **Streaming:** Streaming (community)
- **First-token / chunk latency:** Not published (Resemble's hosted service claims sub-200 ms)
- **Quality (MOS / Elo / arena):** **AA Elo 1022 (#14)**
- **Languages:** Multilingual V3 incl. **French**; Turbo/Nano English
- **License:** code: MIT; weights: MIT
- **Hardware:** GPU; Nano 3× RT on 8 CPU cores
- **Last commit / update:** Pushed 2026-11-04
- **Community activity:** **Retired** Aug 2026 (README)
- **Score breakdown:** 14 + 13 + 11 + 15 + 10 + 8 + 0 = 71
- **Strengths for us:** MIT cloning with French.
- **Gaps / difficulties:** Retired, no support.
- **What we could enhance:** Fork if needed.

### TTS #16. MeloTTS — **70**

- **Get it:** <https://github.com/myshell-ai/MeloTTS>
- **Parameters:** ~50M est.
- **Architecture:** VITS-based
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** Real time on CPU (README)
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** en (US/UK/AU/IN), **fr**, es, zh, ja, ko
- **License:** code: MIT; weights: MIT
- **Hardware:** CPU
- **Last commit / update:** Pushed 2024-12-24
- **Community activity:** Dead-ish (★7.7k)
- **Score breakdown:** 12 + 8 + 10 + 15 + 14 + 10 + 1 = 70
- **Strengths for us:** French on CPU, MIT.
- **Gaps / difficulties:** Stale, robotic vs 2026 models.
- **What we could enhance:** —

### TTS #17. Deepgram Aura-2 (commercial reference, not open source) — **70**

- **Get it:** <https://deepgram.com/pricing>
- **Parameters:** n/a
- **Architecture:** Proprietary
- **Streaming:** True streaming
- **First-token / chunk latency:** Sub-200 ms (vendor)
- **Quality (MOS / Elo / arena):** n/a here
- **Languages:** Aura-2: 7 languages (French not verified); Deepgram Flux TTS (Oct 2026): 41 languages
- **License:** code: n/a; weights: Commercial
- **Hardware:** Cloud; Enterprise self-host
- **Last commit / update:** n/a
- **Community activity:** Commercial
- **Score breakdown:** 18 + 13 + 9 + 5 + 10 + 10 + 5 = 70
- **Strengths for us:** Cheapest commercial ($30/1M PAYG, $27 Growth); same vendor as STT.
- **Gaps / difficulties:** Quality behind ElevenLabs/Fish (per TextToLab).
- **What we could enhance:** —

### TTS #18. MOSS-TTS-Nano — **69**

- **Get it:** <https://github.com/OpenMOSS/MOSS-TTS-Nano>
- **Parameters:** 100M (142M checkpoint)
- **Architecture:** Small LM TTS
- **Streaming:** True streaming (CPU real time, vendor)
- **First-token / chunk latency:** Not published
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** Multilingual incl. **French**
- **License:** code: Apache-2.0 file, but README says not yet licensed for redistribution; weights: Apache-2.0 (HF)
- **Hardware:** CPU, ONNX
- **Last commit / update:** Pushed 2026-11-28
- **Community activity:** Medium (★4.8k)
- **Score breakdown:** 15 + 10 + 11 + 6 + 14 + 10 + 3 = 69
- **Strengths for us:** CPU, French.
- **Gaps / difficulties:** Licence contradiction.
- **What we could enhance:** Wait for licence fix.

### TTS #19. NeuTTS Air / Nano (incl. Nano-French) / 2e — **68**

- **Get it:** <https://github.com/neuphonic/neutts>
- **Parameters:** 748M (Air), 229M (Nano), 236M (2e)
- **Architecture:** LM (Qwen-based) + NeuCodec
- **Streaming:** Streaming (GGUF)
- **First-token / chunk latency:** Not published here
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** Air/2e English; Nano French/Spanish/German variants
- **License:** code: Apache-2.0; weights: Air & 2e Apache-2.0; Nano family 'other' licence (not verified)
- **Hardware:** CPU, GGUF q4/q8
- **Last commit / update:** Pushed 2026-07-22; HF 2026-11-16
- **Community activity:** Medium (★6.4k)
- **Score breakdown:** 13 + 11 + 9 + 10 + 12 + 10 + 3 = 68
- **Strengths for us:** On-device cloning; a French Nano exists.
- **Gaps / difficulties:** Nano licence unverified; quality vs Pocket unknown.
- **What we could enhance:** Check Nano licence.

### TTS #20. Supertonic 2 — **68**

- **Get it:** <https://huggingface.co/Supertone/supertonic-2>
- **Parameters:** ~66M est.
- **Architecture:** ONNX flow model
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** RTF published on M4 Pro (card)
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** en, ko, es, pt, **fr**
- **License:** code: MIT; weights: OpenRAIL-M (use restrictions)
- **Hardware:** CPU/WebGPU
- **Last commit / update:** Repo archived Sep 2026
- **Community activity:** Dead
- **Score breakdown:** 14 + 9 + 10 + 10 + 15 + 10 + 0 = 68
- **Strengths for us:** Fast CPU French.
- **Gaps / difficulties:** Archived.
- **What we could enhance:** —

### TTS #21. Matcha-TTS — **68**

- **Get it:** <https://github.com/shivammehta25/Matcha-TTS>
- **Parameters:** ~18M
- **Architecture:** Conditional flow matching
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** Very fast (non-AR)
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** Train your own (LJSpeech/VCTK)
- **License:** code: MIT; weights: MIT (dataset licences apply)
- **Hardware:** CPU/GPU
- **Last commit / update:** Pushed 2026-12-08
- **Community activity:** Low-medium
- **Score breakdown:** 12 + 8 + 6 + 15 + 14 + 10 + 3 = 68
- **Strengths for us:** Train a cheap 8 kHz-native voice.
- **Gaps / difficulties:** Needs data.
- **What we could enhance:** Train on 10–20 h of a Québécois speaker at 8/16 kHz.

### TTS #22. OpenVoice v2 — **66**

- **Get it:** <https://github.com/myshell-ai/OpenVoice>
- **Parameters:** Not published
- **Architecture:** MeloTTS base + tone-colour converter
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** n/a
- **Quality (MOS / Elo / arena):** **AA Elo 955 (#16)**
- **Languages:** en, es, **fr**, zh, ja, ko
- **License:** code: MIT; weights: MIT
- **Hardware:** CPU/GPU
- **Last commit / update:** Pushed 2025-04-19
- **Community activity:** Low (★38k, stale)
- **Score breakdown:** 10 + 9 + 11 + 15 + 11 + 9 + 1 = 66
- **Strengths for us:** MIT cloning with French.
- **Gaps / difficulties:** Dated quality.
- **What we could enhance:** —

### TTS #23. Piper (OHF-Voice/piper1-gpl) — **65**

- **Get it:** <https://github.com/OHF-Voice/piper1-gpl> · <https://huggingface.co/rhasspy/piper-voices>
- **Parameters:** ~15–60M per voice
- **Architecture:** VITS (ONNX)
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** Real time on Raspberry Pi
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** Many; French = **fr_FR only** (no fr_CA folder on HF), en_US/en_GB
- **License:** code: GPL-3.0; weights: Per voice (dataset licences vary)
- **Hardware:** CPU; 16/22 kHz output
- **Last commit / update:** Pushed 2026-12-08; v1.9.0 2026-12-03
- **Community activity:** High (★6.6k)
- **Score breakdown:** 14 + 6 + 9 + 7 + 15 + 10 + 4 = 65
- **Strengths for us:** Cheapest; trainable; low-quality 16 kHz voices suit 8 kHz.
- **Gaps / difficulties:** GPL engine; robotic; no fr-CA.
- **What we could enhance:** Train a fr_CA voice (piper training recipe, ~1–2 h minimum, more is better).

### TTS #24. Maya1 — **64**

- **Get it:** <https://huggingface.co/maya-research/maya1>
- **Parameters:** 3.3B
- **Architecture:** Llama-style LM over SNAC
- **Streaming:** True streaming
- **First-token / chunk latency:** Not published
- **Quality (MOS / Elo / arena):** **AA Elo 1048 (#11)**
- **Languages:** English
- **License:** code: n/a; weights: Apache-2.0 (component notes in card)
- **Hardware:** GPU
- **Last commit / update:** HF 2026-10-13
- **Community activity:** Medium
- **Score breakdown:** 14 + 15 + 5 + 14 + 7 + 6 + 3 = 64
- **Strengths for us:** Voice design by description.
- **Gaps / difficulties:** English, 3B.
- **What we could enhance:** —

### TTS #25. Zonos v0.1 — **62**

- **Get it:** <https://github.com/Zyphra/Zonos>
- **Parameters:** 1.62B
- **Architecture:** Transformer / hybrid over DAC codec
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** n/a
- **Quality (MOS / Elo / arena):** AA Elo 1000 (anchor, #15)
- **Languages:** en, ja, zh, **fr**, de
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU 6 GB+
- **Last commit / update:** Pushed 2025-03-05
- **Community activity:** Dead (superseded by ZONOS3)
- **Score breakdown:** 10 + 12 + 11 + 15 + 7 + 6 + 1 = 62
- **Strengths for us:** —
- **Gaps / difficulties:** Stale.
- **What we could enhance:** —

### TTS #26. Orpheus 3B (+ French research release) — **61**

- **Get it:** <https://github.com/canopyai/Orpheus-TTS>
- **Parameters:** 3.78B
- **Architecture:** Llama-3.2-3B LM over SNAC
- **Streaming:** True streaming
- **First-token / chunk latency:** ~200 ms (vendor, unverified here)
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** English; French research model
- **License:** code: Apache-2.0; weights: Apache-2.0 on HF (Llama 3.2 base terms apply)
- **Hardware:** GPU
- **Last commit / update:** Pushed 2025-12-05
- **Community activity:** Low (★6.4k)
- **Score breakdown:** 15 + 13 + 8 + 11 + 7 + 6 + 1 = 61
- **Strengths for us:** Expressive.
- **Gaps / difficulties:** Stale, 3B.
- **What we could enhance:** —

### TTS #27. GPT-SoVITS — **61**

- **Get it:** <https://github.com/bilibili/GPT-SoVITS>
- **Parameters:** ~130M core
- **Architecture:** GPT + SoVITS
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** n/a
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** zh, en, ja, ko, yue (no French)
- **License:** code: MIT; weights: MIT
- **Hardware:** GPU/CPU
- **Last commit / update:** Pushed 2026-11-11
- **Community activity:** High (★64.5k)
- **Score breakdown:** 10 + 12 + 4 + 15 + 8 + 8 + 4 = 61
- **Strengths for us:** Few-shot cloning UI.
- **Gaps / difficulties:** No French.
- **What we could enhance:** —

### TTS #28. Dia / Dia2 — **60**

- **Get it:** <https://github.com/nari-labs/dia2>
- **Parameters:** 1.6B / 1.9B
- **Architecture:** Dialogue LM over codec
- **Streaming:** Dia2 streaming
- **First-token / chunk latency:** n/a
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** English
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU
- **Last commit / update:** Pushed 2025-11-29
- **Community activity:** Low
- **Score breakdown:** 14 + 12 + 4 + 15 + 7 + 6 + 2 = 60
- **Strengths for us:** —
- **Gaps / difficulties:** English, stale.
- **What we could enhance:** —

### TTS #29. StyleTTS 2 — **60**

- **Get it:** <https://github.com/yl4579/StyleTTS2>
- **Parameters:** ~150M est.
- **Architecture:** Style diffusion + adversarial
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** Fast
- **Quality (MOS / Elo / arena):** AA Elo 886 (#19)
- **Languages:** English
- **License:** code: MIT; weights: Pretrained weights require disclosure of synthetic speech
- **Hardware:** GPU/CPU
- **Last commit / update:** Pushed 2024-03-07
- **Community activity:** Dead
- **Score breakdown:** 12 + 9 + 4 + 12 + 13 + 9 + 1 = 60
- **Strengths for us:** —
- **Gaps / difficulties:** Dead.
- **What we could enhance:** —

### TTS #30. Kani-TTS 370M — **56**

- **Get it:** <https://github.com/nineninesix-ai/kani-tts>
- **Parameters:** 370M
- **Architecture:** LFM2 LM + NanoCodec
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** ~1 s per 15 s of audio (card)
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** en, de, zh, ko, ar, es (no French)
- **License:** code: Apache-2.0 (badge); weights: LFM 1.0 licence (HF metadata) — conflicts with badge
- **Hardware:** GPU
- **Last commit / update:** Pushed 2025-11-02
- **Community activity:** Low
- **Score breakdown:** 13 + 10 + 4 + 7 + 11 + 9 + 2 = 56
- **Strengths for us:** —
- **Gaps / difficulties:** Licence conflict, no French.
- **What we could enhance:** —

### TTS #31. Sesame CSM-1B — **52**

- **Get it:** <https://github.com/SesameAILabs/csm>
- **Parameters:** 1.55B
- **Architecture:** Llama backbone + Mimi
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** n/a
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** English
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU
- **Last commit / update:** Pushed 2025-05-27
- **Community activity:** Dead
- **Score breakdown:** 10 + 13 + 4 + 12 + 6 + 6 + 1 = 52
- **Strengths for us:** —
- **Gaps / difficulties:** Stale.
- **What we could enhance:** —

### TTS #32. Parler-TTS — **52**

- **Get it:** <https://github.com/huggingface/parler-tts>
- **Parameters:** 0.9B / 2.3B
- **Architecture:** Description-conditioned LM
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** n/a
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** English
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU
- **Last commit / update:** Pushed 2024-12-10
- **Community activity:** Dead
- **Score breakdown:** 9 + 9 + 3 + 15 + 8 + 7 + 1 = 52
- **Strengths for us:** —
- **Gaps / difficulties:** Stale.
- **What we could enhance:** —

### TTS #33. Step-Audio-EditX — **46**

- **Get it:** <https://huggingface.co/stepfun-ai/Step-Audio-EditX>
- **Parameters:** 3.53B
- **Architecture:** LLM audio editor/TTS
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **Quality (MOS / Elo / arena):** **AA Elo 1099 (#7)**
- **Languages:** en, zh (+ dialects)
- **License:** code: Apache-2.0 (Step-Audio repos); weights: Not declared on HF
- **Hardware:** 12–16 GB GPU; AWQ 6–8 GB
- **Last commit / update:** HF 2026-02-14
- **Community activity:** Low
- **Score breakdown:** 6 + 16 + 5 + 8 + 4 + 5 + 2 = 46
- **Strengths for us:** Emotion editing.
- **Gaps / difficulties:** Licence unclear; not real-time.
- **What we could enhance:** —

### TTS #34. IndexTTS-2 — **45**

- **Get it:** <https://github.com/index-tts/index-tts>
- **Parameters:** Not published here
- **Architecture:** AR LM with duration control
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** en, zh
- **License:** code: bilibili licence; weights: bilibili licence (separate licence for very large companies)
- **Hardware:** GPU
- **Last commit / update:** Pushed 2026-09-29
- **Community activity:** High (★25.5k)
- **Score breakdown:** 6 + 15 + 4 + 5 + 6 + 6 + 3 = 45
- **Strengths for us:** Emotion control.
- **Gaps / difficulties:** No French; restricted licence.
- **What we could enhance:** —

### TTS #35. Bark — **42**

- **Get it:** <https://github.com/suno-ai/bark>
- **Parameters:** ~1B
- **Architecture:** GPT-style over EnCodec
- **Streaming:** Batch
- **First-token / chunk latency:** Slow
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** 13 incl. French
- **License:** code: MIT; weights: MIT
- **Hardware:** GPU
- **Last commit / update:** Pushed 2024-08-19
- **Community activity:** Dead
- **Score breakdown:** 3 + 7 + 9 + 15 + 3 + 5 + 0 = 42
- **Strengths for us:** —
- **Gaps / difficulties:** Slow, hallucinates.
- **What we could enhance:** —

### TTS #36. Tortoise TTS — **36**

- **Get it:** <https://github.com/neonbjb/tortoise-tts>
- **Parameters:** ~1B
- **Architecture:** AR + diffusion
- **Streaming:** Batch
- **First-token / chunk latency:** Very slow
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** English
- **License:** code: Apache-2.0; weights: Apache-2.0
- **Hardware:** GPU
- **Last commit / update:** Pushed 2024-11-19
- **Community activity:** Dead
- **Score breakdown:** 1 + 10 + 3 + 15 + 2 + 5 + 0 = 36
- **Strengths for us:** —
- **Gaps / difficulties:** Too slow.
- **What we could enhance:** —

### TTS #37. Voxtral TTS 4B (2603) — **30** (capped: non-commercial weights; raw 66)

- **Get it:** <https://huggingface.co/mistralai/Voxtral-4B-TTS-2603>
- **Parameters:** ~4B
- **Architecture:** LM TTS
- **Streaming:** True streaming
- **First-token / chunk latency:** 70 ms at concurrency 1; 552 ms at 32 (card)
- **Quality (MOS / Elo / arena):** **AA Elo 1096 (#8)**
- **Languages:** 9 incl. **French**
- **License:** code: n/a; weights: **CC-BY-NC-4.0**
- **Hardware:** ≥16 GB GPU
- **Last commit / update:** HF 2026-03-31
- **Community activity:** Medium
- **Score breakdown:** 19 + 16 + 12 + 0 + 10 + 6 + 3 = 66 → capped at 30 (non-commercial weights)
- **Strengths for us:** Excellent latency and French.
- **Gaps / difficulties:** NC weights (surprise: Voxtral STT is Apache).
- **What we could enhance:** Use Mistral's paid API ($16/1M chars per AA) if needed.

### TTS #38. Fish Audio Drama 3 — **30** (capped: restricted / research weights; raw 69)

- **Get it:** <https://github.com/fishaudio/fish-speech> · <https://huggingface.co/fishaudio/drama-3>
- **Parameters:** 35.9B MoE, 3B active
- **Architecture:** MoE LM + vocoder
- **Streaming:** True streaming (SGLang-Omni)
- **First-token / chunk latency:** <100 ms first audio single stream on H200; RTF 0.80 at 64 concurrency (card)
- **Quality (MOS / Elo / arena):** **AA open-weights Elo 1279 (#1)**
- **Languages:** 83 incl. French
- **License:** code: Fish Audio licence (repo); weights: Fish Audio research/community licence (HF tag 'fish-audio-research-license'; commercial only under a revenue cap per earlier digest)
- **Hardware:** ~52 GB est.; H200
- **Last commit / update:** Pushed 2026-10-29
- **Community activity:** High (★34.1k)
- **Score breakdown:** 18 + 20 + 12 + 2 + 9 + 3 + 5 = 69 → capped at 30 (restricted / research weights)
- **Strengths for us:** Best open quality.
- **Gaps / difficulties:** Licence blocks commercial use at our scale.
- **What we could enhance:** Buy a commercial licence or use Fish API ($15/1M chars).

### TTS #39. Breeze TTS 2 — **30** (capped: non-commercial weights; raw 56)

- **Get it:** <https://huggingface.co/BreezeBlue/Breeze-TTS-2>
- **Parameters:** 3.47B
- **Architecture:** LM TTS
- **Streaming:** True streaming (24 kHz PCM API)
- **First-token / chunk latency:** Not published
- **Quality (MOS / Elo / arena):** **AA Elo 1227 (#3)**
- **Languages:** English, Chinese
- **License:** code: Apache-2.0; weights: Research and non-commercial only
- **Hardware:** GPU
- **Last commit / update:** HF 2026-09-09
- **Community activity:** High (1k likes)
- **Score breakdown:** 16 + 19 + 4 + 0 + 8 + 6 + 3 = 56 → capped at 30 (non-commercial weights)
- **Strengths for us:** —
- **Gaps / difficulties:** NC; no French.
- **What we could enhance:** —

### TTS #40. Fish Audio S2 Pro / OpenAudio S1 Mini — **30** (capped: non-commercial weights; raw 63)

- **Get it:** <https://huggingface.co/fishaudio/s2-pro>
- **Parameters:** 4.56B / ~0.5B
- **Architecture:** Dual-AR
- **Streaming:** Streaming
- **First-token / chunk latency:** n/a
- **Quality (MOS / Elo / arena):** AA Elo 1103 (#5) / 1043 (#12)
- **Languages:** 80+ incl. French
- **License:** code: Fish licence; weights: S2 Pro research licence; S1 Mini CC-BY-NC-SA
- **Hardware:** GPU
- **Last commit / update:** HF 2026-03
- **Community activity:** High
- **Score breakdown:** 16 + 17 + 12 + 0 + 8 + 6 + 4 = 63 → capped at 30 (non-commercial weights)
- **Strengths for us:** —
- **Gaps / difficulties:** NC.
- **What we could enhance:** —

### TTS #41. Higgs Audio v3 TTS 4B / v2 — **30** (capped: non-commercial weights; raw 54)

- **Get it:** <https://github.com/boson-ai/higgs-audio>
- **Parameters:** 4.66B (v3) / 5.77B (v2)
- **Architecture:** LLM + Higgs tokenizer (8 codebooks, 25 fps)
- **Streaming:** Streaming
- **First-token / chunk latency:** n/a
- **Quality (MOS / Elo / arena):** AA Elo 1032 (#13, v3)
- **Languages:** 100+ incl. French
- **License:** code: Apache-2.0 (repo); weights: v3: Boson research & non-commercial licence; v2: Boson community licence
- **Hardware:** GPU
- **Last commit / update:** Pushed 2026-06-05
- **Community activity:** Medium (★8.4k)
- **Score breakdown:** 14 + 14 + 12 + 0 + 6 + 5 + 3 = 54 → capped at 30 (non-commercial weights)
- **Strengths for us:** —
- **Gaps / difficulties:** NC.
- **What we could enhance:** —

### TTS #42. OmniVoice / ZipVoice (k2-fsa) — **30** (capped: non-commercial weights; raw 57)

- **Get it:** <https://github.com/k2-fsa/OmniVoice>
- **Parameters:** 613M
- **Architecture:** Diffusion-LM style
- **Streaming:** Batch (RTF 0.025)
- **First-token / chunk latency:** n/a
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** 600+ incl. French
- **License:** code: Apache-2.0; weights: **CC-BY-NC** (Emilia data)
- **Hardware:** GPU
- **Last commit / update:** Pushed 2026-11-23
- **Community activity:** High (★17.9k)
- **Score breakdown:** 8 + 14 + 12 + 0 + 12 + 7 + 4 = 57 → capped at 30 (non-commercial weights)
- **Strengths for us:** —
- **Gaps / difficulties:** NC.
- **What we could enhance:** Retrain on commercial data (code is Apache).

### TTS #43. F5-TTS / E2-TTS — **30** (capped: non-commercial weights; raw 54)

- **Get it:** <https://github.com/SWivid/F5-TTS>
- **Parameters:** 337M
- **Architecture:** Flow matching (DiT)
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** n/a
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** en, zh (community fr fine-tunes)
- **License:** code: MIT; weights: **CC-BY-NC-4.0**
- **Hardware:** GPU
- **Last commit / update:** Pushed 2026-12-08
- **Community activity:** High (★15.7k)
- **Score breakdown:** 10 + 14 + 9 + 0 + 9 + 7 + 5 = 54 → capped at 30 (non-commercial weights)
- **Strengths for us:** —
- **Gaps / difficulties:** NC.
- **What we could enhance:** Retrain on commercial data.

### TTS #44. Phonon 40M French / multilingual — **30** (capped: non-commercial weights; raw 71)

- **Get it:** <https://huggingface.co/gradium/phonon-40m-fr>
- **Parameters:** 40M (51M)
- **Architecture:** Mimi-based small LM
- **Streaming:** True streaming
- **First-token / chunk latency:** n/a
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** **French**; multilingual en/fr/de/es/pt
- **License:** code: n/a; weights: **CC-BY-NC-4.0**
- **Hardware:** CPU
- **Last commit / update:** HF 2026-12-08
- **Community activity:** High
- **Score breakdown:** 18 + 14 + 12 + 0 + 15 + 10 + 2 = 71 → capped at 30 (non-commercial weights)
- **Strengths for us:** Would be ideal for fr-CA on CPU.
- **Gaps / difficulties:** NC.
- **What we could enhance:** Negotiate a licence with Gradium.

### TTS #45. Spark-TTS 0.5B — **30** (capped: non-commercial weights; raw 37)

- **Get it:** <https://github.com/SparkAudio/Spark-TTS>
- **Parameters:** 0.5B
- **Architecture:** Qwen2.5 LM + BiCodec
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** en, zh
- **License:** code: Apache-2.0; weights: CC-BY-NC-SA-4.0
- **Hardware:** GPU
- **Last commit / update:** Pushed 2025-04-09
- **Community activity:** Dead
- **Score breakdown:** 6 + 12 + 4 + 0 + 8 + 7 + 0 = 37 → capped at 30 (non-commercial weights)
- **Strengths for us:** —
- **Gaps / difficulties:** NC, stale.
- **What we could enhance:** —

### TTS #46. Coqui XTTS-v2 (idiap fork) — **30** (capped: non-commercial weights; raw 56)

- **Get it:** <https://github.com/idiap/coqui-ai-TTS> · <https://huggingface.co/coqui/XTTS-v2>
- **Parameters:** ~470M est.
- **Architecture:** GPT + HiFi-GAN
- **Streaming:** True streaming (<200 ms)
- **First-token / chunk latency:** <200 ms (vendor)
- **Quality (MOS / Elo / arena):** AA Elo 915 (#18)
- **Languages:** 17 incl. French
- **License:** code: MPL-2.0; weights: **Coqui Public Model Licence (non-commercial)**; Coqui is defunct, so no commercial licence can be bought
- **Hardware:** GPU
- **Last commit / update:** Fork pushed 2026-12-05
- **Community activity:** Medium (fork)
- **Score breakdown:** 16 + 9 + 12 + 0 + 8 + 7 + 4 = 56 → capped at 30 (non-commercial weights)
- **Strengths for us:** —
- **Gaps / difficulties:** NC.
- **What we could enhance:** —

### TTS #47. MaskGCT (Amphion) — **30** (capped: non-commercial weights; raw 38)

- **Get it:** <https://github.com/open-mmlab/Amphion>
- **Parameters:** ~1B
- **Architecture:** Masked generative codec TTS
- **Streaming:** Batch
- **First-token / chunk latency:** n/a
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** en, zh, ko, ja, fr, de
- **License:** code: MIT; weights: CC-BY-NC-4.0
- **Hardware:** GPU
- **Last commit / update:** Pushed 2026-03-25
- **Community activity:** Low
- **Score breakdown:** 3 + 13 + 11 + 0 + 4 + 5 + 2 = 38 → capped at 30 (non-commercial weights)
- **Strengths for us:** —
- **Gaps / difficulties:** NC.
- **What we could enhance:** —

### TTS #48. Llasa 1B / 3B — **30** (capped: non-commercial weights; raw 38)

- **Get it:** <https://huggingface.co/HKUSTAudio/Llasa-1B>
- **Parameters:** 1.37B / 4.0B
- **Architecture:** Llama LM over X-codec2
- **Streaming:** Pseudo-streaming
- **First-token / chunk latency:** n/a
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** en, zh
- **License:** code: n/a; weights: CC-BY-NC-4.0
- **Hardware:** GPU
- **Last commit / update:** HF 2025-05-10
- **Community activity:** Low
- **Score breakdown:** 8 + 12 + 4 + 0 + 6 + 6 + 2 = 38 → capped at 30 (non-commercial weights)
- **Strengths for us:** —
- **Gaps / difficulties:** NC.
- **What we could enhance:** —

### TTS #49. VibeVoice TTS (1.5B / Realtime-0.5B) — **30** (capped: research-only; raw 42)

- **Get it:** <https://github.com/microsoft/VibeVoice>
- **Parameters:** 2.7B / 1.0B
- **Architecture:** LLM + diffusion head
- **Streaming:** Realtime-0.5B streams
- **First-token / chunk latency:** ~300 ms first audible (card)
- **Quality (MOS / Elo / arena):** AA Elo 954 (1.5B)
- **Languages:** English
- **License:** code: MIT (TTS code removed from repo); weights: MIT, but research-only; card prohibits telephone 'live deep-fake' uses
- **Hardware:** GPU
- **Last commit / update:** Pushed 2026-10-08
- **Community activity:** Restricted
- **Score breakdown:** 14 + 10 + 4 + 0 + 7 + 6 + 1 = 42 → capped at 30 (research-only)
- **Strengths for us:** —
- **Gaps / difficulties:** Research-only.
- **What we could enhance:** —

### TTS #50. MARS5 — **28**

- **Get it:** <https://github.com/Camb-ai/MARS5-TTS>
- **Parameters:** ~1.2B
- **Architecture:** AR + diffusion
- **Streaming:** Batch
- **First-token / chunk latency:** Slow
- **Quality (MOS / Elo / arena):** n/a
- **Languages:** English
- **License:** code: AGPL-3.0; weights: AGPL-3.0
- **Hardware:** GPU
- **Last commit / update:** Pushed 2024-08-01
- **Community activity:** Dead
- **Score breakdown:** 3 + 9 + 3 + 5 + 3 + 5 + 0 = 28
- **Strengths for us:** —
- **Gaps / difficulties:** AGPL, stale.
- **What we could enhance:** —


## 7. Sizing for 400 streams

All figures are **rough**. Vendor throughput claims are labelled, and everything derived from them is **est.** Plan on measuring streams per GPU at your own p95 latency target before buying hardware.

### Assumptions (est.)

- STT runs on the **caller leg only**: 400 concurrent streams at full occupancy.
- The agent speaks about **40% of call time**, so about **160 simultaneous TTS streams** at full occupancy (est.; measure from your own call logs).
- Speech is about **15 characters per second** (est.), so TTS needs about 2,400 characters/s, or 8.64M characters per hour at full occupancy.
- Production keeps N+1 redundancy.

### STT

| Candidate | Published throughput | Rough count for 400 streams |
|---|---|---|
| Nemotron 3.5 ASR Streaming 0.6B | 240–2,400 streams per H100, depending on chunk size (vendor claim, card chart); ~4 GB at batch 32 | **2 H100 + 1 spare** at the conservative end (est.). Smaller GPUs: not published, measure |
| Kyutai stt-1b-en_fr | "An H100 can process 400 streams" (vendor claim); 64 connections at 3× real time on an L40S (Unmute, vendor) | **1 H100 + 1 spare**, or **~7 L40S + 1 spare** (400 ÷ 64, est.) |
| Voxtral Mini 4B Realtime | Not published | Unknown; a 4.4B model will need noticeably more GPU per stream than the 0.6B Nemotron (est.). Benchmark it in vLLM |
| Qwen3-ASR 1.7B (streaming) | No batching in streaming mode | **Not viable for 400 live streams.** Use it as a post-call or second-pass model |
| Moonshine v2 Medium (English) | 258 ms per update on an M3 (latency, not throughput) | Streams per CPU core not published; measure |
| Deepgram Nova-3 / Flux *(commercial reference)* | n/a | 24,000 min/hour at full occupancy: Nova-3 $100.80/h (Growth $0.0042) to $115.20/h (PAYG promo $0.0048); Flux $136.80/h (Growth) to $156/h (PAYG). At 220 busy hours a month: **~$22k (Nova-3 Growth) to ~$30k (Flux Growth) per month**; 24/7 (730 h): **~$74k–100k per month** (est.) |

### TTS

| Candidate | Published throughput | Rough count for ~160 simultaneous speaking streams |
|---|---|---|
| Pocket TTS (CPU) | ~6× real time on 2 cores of an M4 MacBook Air; 450 MB RAM per process | ~3 real-time streams per core (est., assumes linear scaling) → ~54 cores + 30% headroom ≈ **70 x86 cores, e.g. 2 × 48-core servers** (est.) |
| ZONOS3-Mini (GPU) | 80 ms time to first audio at 8 concurrent on one H100 (vendor) | Peak streams per GPU not captured; measure in SGLang-Omni |
| Qwen3-TTS / CosyVoice3 / VoxCPM2 (GPU) | VoxCPM2 RTF 0.13–0.30 on an RTX 4090 (vendor) | Not published at concurrency; measure |
| Reference point: Voxtral TTS 4B *(NC, not usable)* | 1,430 characters/s per GPU at 32 concurrent, 552 ms latency (card) | ~2 GPUs for 2,400 characters/s (est.). That's a useful yardstick for any ~4B LM-based TTS |
| Reference point: Fish Drama 3 *(restricted)* | RTF 0.80 at 64 concurrent on one H200 (card) | ~3 H200 (est.) |
| Commercial *(reference)* | n/a | 8.64M characters per hour → Aura-2 $233–259/h, ElevenLabs Flash $346–432/h. At 220 busy hours a month: **~$51k–57k (Aura-2) or ~$76k–95k (ElevenLabs)** (est.) |

### What the Mac Mini M5 Pro (64 GB) can realistically do

The M5 Pro core count and Neural Engine throughput are not verified here, so these are estimates.

- **Yes:**
  - Full dev environment for the whole cascade.
  - Offline benchmarking of every MLX/CPU-capable model: Kyutai STT (MLX), Moonshine, Parakeet/Granite (MLX), Pocket TTS, ZONOS3-Mini (Metal port), Libra-TTS (MLX).
  - A **small live pilot of roughly 10–30 lines**, for example Kyutai stt-1b MLX, or Moonshine for English, plus Pocket TTS on the CPU cores (est.).
  - Pocket TTS alone could cover a few dozen simultaneous speaking streams (est.).
- **No:**
  - Nemotron/Riva (CUDA-only).
  - Anything near 400 lines.
  - High-availability production.
  - The GPU cluster is required for production STT at 400 streams. A CPU pool is enough for Pocket TTS.

## 8. Recommended architecture and pilot plan

### Architecture

```
PSTN / SIP trunk (G.711 μ-law 8 kHz)
  → media server (FreeSWITCH / Asterisk / LiveKit SIP / Pipecat transport)
  → decode μ-law → soxr upsample to 16 kHz → Silero-style VAD
  → language routing: DID / IVR choice ("Pour le français, faites le 9") + model LangID as backup
  → STT (streaming partials + finals)  ──→  turn detector  ──→  LLM
  → TTS (streaming PCM 24–44.1 kHz) → resample to 8 kHz → μ-law encode → caller
  → post-call: high-accuracy batch transcript + diarization for QA, analytics and fine-tuning data
```

| Layer | Primary | Fallback / alternative |
|---|---|---|
| Live STT, fr-CA + en-CA | **Nemotron 3.5 ASR Streaming 0.6B**, chunk 160–560 ms, NeMo/Riva on the H100/L40S pool, fine-tuned on our calls | **Kyutai stt-1b-en_fr** (separate GPU pool or the Mac), then **Deepgram Nova-3 en-CA/fr-CA** as cloud failover behind a circuit breaker |
| Live STT, English-only lines (optional) | Nemotron ASR Streaming EN v2603, if the pilot shows a WER gain | Moonshine v2 Medium on CPU |
| Turn detection | Kyutai semantic VAD, or Parakeet-Realtime-EOU-120M (English) running beside the STT | Benchmark against Deepgram Flux's end-of-turn |
| Post-call transcripts | **Cohere Transcribe 2** (Apache, French) or **Granite Speech 5.0 2B** (2,000-term keyword biasing) | Qwen3-ASR 1.7B; Nemotron 3.5 Transcribe as a pseudo-labeller |
| TTS en-CA | **Pocket TTS** with a cloned, licensed Canadian English voice (CPU pool) | Phonon 31M en (Apache, Elo 1103), Kokoro-82M, or ZONOS3-Mini on GPU |
| TTS fr-CA | **Pocket TTS** with a cloned, licensed Québécois voice | **ZONOS3-Mini** (GPU) or Qwen3-TTS; Magpie-TTS if staying all-NVIDIA (check its accent) |

Supporting work:
- **Text normalisation:** fr-CA numbers, dates and currency ("25,50 $"), plus a pronunciation lexicon for Canadian place names and brand names.
- **Voice consent:** sign voice-actor contracts that cover synthetic voice use.
- **Privacy:** keep call audio in Canada to satisfy PIPEDA and Québec Law 25 (confirm with counsel).

### Pilot plan

1. **Data (weeks 0–1).**
   - Collect consented 8 kHz calls: **≥10 h en-CA and ≥10 h fr-CA as a held-out test set**, human-transcribed verbatim.
   - Tag each call by condition: handset, speakerphone, car, clipped/loud, accented, noisy.
   - Separately, collect **50–100 h per language for fine-tuning**. NVIDIA says 10–50 h already gives clear gains on Nemotron.
2. **Offline STT bake-off (weeks 1–2).**
   - Models: Nemotron 3.5 (160 ms and 560 ms chunks), Nemotron EN, Kyutai stt-1b, Voxtral Realtime (480 ms), Qwen3-ASR 1.7B, and Moonshine Medium (English) on the Mac.
   - Compare against Deepgram Nova-3 (en-CA/fr-CA) and Flux.
   - Metrics:
     - normalised WER per condition
     - entity accuracy (names, numbers, postal codes, account IDs)
     - time to first partial
     - final latency after end of speech
     - partial-result stability (how often interim words get rewritten)
3. **Load test (weeks 2–3).** Find streams per GPU (H100, L40S) at a p95 final latency of ≤300 ms after end-of-utterance. Find Mac capacity for the edge models.
4. **TTS bake-off (weeks 2–3).**
   - Render 50 agent prompts per language through Pocket TTS, ZONOS3-Mini, Qwen3-TTS, Magpie, and a commercial reference (Aura-2 or ElevenLabs).
   - Push every sample through **8 kHz μ-law** before listening.
   - Run a MUSHRA/MOS test with ≥20 native Québécois and ≥20 Canadian English listeners.
   - Measure time to first audio at p50/p95 with 160 concurrent streams.
5. **Fine-tune (weeks 3–5).**
   - Fine-tune Nemotron 3.5 on our 8 kHz→16 kHz calls, with augmentation: clipping, μ-law re-encoding, packet loss, background noise, speakerphone reverberation.
   - Optionally pseudo-label extra untranscribed calls with Cohere Transcribe 2 or Nemotron 3.5 Transcribe.
   - Re-run step 2.
6. **Shadow and ramp (weeks 6–8).**
   - Run shadow mode on 10–20 live lines (with the Mac as an option), then a 50-line A/B against Deepgram, then ramp to 400.
   - **Go/no-go:** the self-hosted model's WER is within ~1 point of Nova-3 on our fr-CA and en-CA test sets, p95 latency meets the target, and cost per line-hour beats Deepgram at expected occupancy.

## 9. Excluded, dead, or unverified projects

**Excluded by design**
- **Kyutai Moshi**: a full-duplex speech-to-speech model, not a transcriber. NVIDIA PersonaPlex / Nemotron VoiceChat, Qwen3-Omni and Step-Audio 2 are the same category. They are worth a separate evaluation, but not here.
- **MiniCPM-o 5.5** (OpenBMB, 2026-12): a 35B-A3B MoE full-duplex omni-modal agent model (speech+vision in, speech+text+tool calls out). Native full-duplex with 0.88 s P95 latency, Apache-2.0, llama.cpp support. Examples ship Chinese and English only; no stated French support. See [telephony-voice-models.md § 2026-12-30](telephony-voice-models.md#2026-12-30-minicpm-o-55--full-duplex-omni-modal-agent-model) for details.
- **Breeze-ASR-25**: a Taiwanese Mandarin ASR model.
- **Mimi-based models**: Kyutai's Mimi codec underlies Pocket TTS, Kyutai STT/TTS, Phonon and Moshi, so they are covered individually rather than as a category.

**Dead, archived or retired**
- coqui-ai/TTS (original, last push Aug 2024; use the idiap fork, but XTTS weights are NC).
- rhasspy/piper (archived; moved to OHF-Voice/piper1-gpl).
- Chatterbox (retired Aug 2026).
- Supertonic (repo archived, now supertone-oss-archive).
- VibeVoice TTS (code removed).
- fairseq (archived).
- Bark, Tortoise, MARS5, Parler-TTS, StyleTTS2 and Sesame CSM (no meaningful activity in 2026).
- MetaVoice v1 (on the AA board only).

**Seen but not verified, so not ranked (watch list)**
- **Phonon-2.5 English** (600M STT, 4.82 on the Open ASR mirror, #4). Licence and streaming not checked.
- **Higgs Audio v3 STT** (bosonai/higgs-audio-v3-stt). Licence not checked; the v3 TTS is NC.
- **Moonshine Voice TTS** (the README lists French TTS). Licence and quality not checked.
- **Leaderboard newcomers not checked:** ARK-ASR-0.6B, Audio8-ASR-0.1B, Musci-ASR, Kroko-ASR-XL-EN-Offline (6.59, Kroko community licence), TranscribePsy-250M, and Meta omniASR (omniasr-llm-7b-v2 9.51, omniasr-ctc-7b-v2 13.3).
- **MOSS-TTSD** (dialogue TTS, pushed 2026-12-01).
- **VoxASR** (community CUDA runtime for Nemotron 3.5 streaming, seen on X 2026-12-08) and **TensorFold** (ZONOS3-Mini on Metal, X 2026-12-08).
- **AssemblyAI Universal 3.6 Pro** *(commercial, not ranked)*: best in Coval's noisy-audio test (2.6% clean, 3.1% clipped, 2.7% phone codec). That's the accuracy ceiling to aim for.
- **Magpie TTS "sub-50 ms first audio"**: appears only in an X reply.

## 10. Sources

**Leaderboards and benchmarks**
- Open ASR Leaderboard (Papers with Code mirror, read 2026-12-09): <https://paperswithcode.co/benchmark/open-asr-leaderboard>; original Space: <https://huggingface.co/spaces/hf-audio/open_asr_leaderboard>
- Coval, "Best Speech-to-Text for Noisy Audio (2026)", 2026-11-10 (WildASR conditions): <https://www.coval.ai/blog/best-speech-to-text-for-noisy-audio/>; Coval benchmarks: <https://benchmarks.coval.ai/>
- Artificial Analysis TTS open-weights leaderboard: <https://artificialanalysis.ai/text-to-speech/leaderboard/selected-voice/open-weights>
- ElevenLabs Flash v2.5 latency and price (Coval-derived): <https://multilingual-tts-api.com/models/elevenlabs-flash-v2-5/>
- Cartesia pricing: <https://cartesia.ai/pricing>
- Deepgram pricing: <https://deepgram.com/pricing>; Aura-2 pricing summary: <https://texttolab.com/blog/deepgram-pricing>

**STT model cards and repos**
- Nemotron 3.5 ASR Streaming: <https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b>; Nemotron ASR Streaming EN: <https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b>; NeMo: <https://github.com/NVIDIA-NeMo/Speech>
- Kyutai DSM: <https://github.com/kyutai-labs/delayed-streams-modeling>; <https://huggingface.co/kyutai/stt-1b-en_fr>
- Voxtral Realtime: <https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602>
- Qwen3-ASR: <https://github.com/QwenLM/Qwen3-ASR>
- Moonshine: <https://github.com/moonshine-ai/moonshine>; <https://huggingface.co/moonshine-ai/moonshine-streaming-medium>
- Parakeet: <https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3>; <https://huggingface.co/nvidia/parakeet-unified-en-0.6b>; <https://huggingface.co/nvidia/parakeet_realtime_eou_120m-v1>
- Canary: <https://huggingface.co/nvidia/canary-1b-v2>; Nemotron 3.5 Transcribe: <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B>
- Cohere Transcribe 2: <https://huggingface.co/CohereLabs/cohere-transcribe-2.0>
- Granite Speech 5.0 blog: <https://huggingface.co/blog/ibm-granite/granite-speech-5>
- Rumble-2-Flash: <https://huggingface.co/Reson8/Rumble-2-Flash> (news: <https://i10x.ai/news/reson8-rumble-2-flash-open-weights-speech-recognition>)
- GigaAM-v4: <https://huggingface.co/ai-sage/GigaAM-v4>; Fluid Speech Pro: <https://huggingface.co/FluidVoice-Labs/fluid-speech-pro>; Parakeet Ultra: <https://huggingface.co/moondream/parakeet-ultra>
- SOV-Transcribe-1: <https://huggingface.co/salesforce-sovereign-intelligence/SOV-Transcribe-1>; Ishiki-ASR: <https://huggingface.co/ishiki-labs/ishiki-asr-1.0>
- sherpa-onnx: <https://github.com/k2-fsa/sherpa-onnx>; Kroko: <https://huggingface.co/Banafo/Kroko-ASR>; Vosk: <https://github.com/alphacep/vosk-api>
- Whisper family: <https://github.com/openai/whisper>, <https://github.com/SYSTRAN/faster-whisper>, <https://github.com/ggml-org/whisper.cpp>, <https://github.com/m-bain/whisperX>, <https://github.com/QuentinFuxa/WhisperLiveKit>, <https://github.com/ufal/SimulStreaming>, <https://github.com/collabora/WhisperLive>

**TTS model cards and repos**
- Pocket TTS: <https://github.com/kyutai-labs/pocket-tts>
- ZONOS3-Mini: <https://huggingface.co/Zyphra/ZONOS3-Mini>; blog: <https://huggingface.co/blog/Zyphra/zonos3-mini>
- Qwen3-TTS: <https://github.com/QwenLM/Qwen3-TTS>; CosyVoice 3: <https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512>
- Magpie TTS: <https://huggingface.co/nvidia/magpie_tts_multilingual_357m>; Phonon: <https://huggingface.co/gradium/phonon-31m-en>
- Kokoro voices: <https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md>; Ming-3.0-tts: <https://github.com/inclusionAI/Ming-3.0-tts>; Libra-TTS: <https://huggingface.co/Ekam/Libra-TTS>
- VoxCPM2: <https://huggingface.co/openbmb/VoxCPM2>; OmniVoice: <https://huggingface.co/k2-fsa/OmniVoice>
- Voxtral TTS: <https://huggingface.co/mistralai/Voxtral-4B-TTS-2603>; Fish Drama 3: <https://huggingface.co/fishaudio/drama-3>; Breeze TTS 2: <https://huggingface.co/BreezeBlue/Breeze-TTS-2>; Higgs v3: <https://huggingface.co/bosonai/higgs-audio-v3-tts-4b>
- Chatterbox: <https://github.com/resemble-ai/chatterbox>; Piper: <https://github.com/OHF-Voice/piper1-gpl>, voices <https://huggingface.co/rhasspy/piper-voices>
- VibeVoice-Realtime: <https://huggingface.co/microsoft/VibeVoice-Realtime-0.5B>

**X posts used for freshness** (practitioner reports, not benchmarks)
- Trelis Research on Cohere Transcribe 2 vs Parakeet and Rumble Flash: <https://x.com/TrelisResearch/status/2130021283559551336>
- Open-source voice-agent stack roundup: <https://x.com/ryan_bishop_blu/status/2130405846018625640>
- AA controlled-voice top 10: <https://x.com/analogalok/status/2126906769230406037>
- GigaAM-v4 streaming: <https://x.com/SympathyLabs/status/2126693516835492168>
- VoxASR runtime: <https://x.com/SyberG3/status/2130111115795267988>
- ZONOS3-Mini on Metal (TensorFold): <https://x.com/ashxhart/status/2130414206662951380>

**Companion docs in this repo:** `telephony-voice-models.md` (starter table, drafted separately) and the general tracker `winning-voice-models.md` in roadius2/Interesting-repos.
