# Telephony Voice Models (STT and TTS)

A tracker of speech-to-text (STT) and text-to-speech (TTS) models for telephony voice agents: phone support lines, Canadian English, running on-prem on modest hardware (Mac mini, mini PCs, a single GPU). The focus is on whether each STT model can stream, how quickly it returns partial results, and how it holds up on phone-quality audio. The commercial reference point is Deepgram. For the broader list of top open voice models, see the [general tracker](https://github.com/roadius2/Interesting-repos/blob/main/winning-voice-models.md) in `roadius2/Interesting-repos`.

Figures come from the 2026-12-09 voice-model digest, the streaming STT research done the same day, the general tracker, and the linked model cards and READMEs. Memory figures marked "est." are computed from parameter counts, not measured.

**Last updated: 2026-12-30**

**Legend**
- **Streaming**
  - **true**: gives interim or partial results as audio arrives.
  - **pseudo**: re-decodes a sliding window, or re-decodes chunks with rollback, or (for TTS) sends out finished chunks, such as one per sentence or a sliced waveform.
  - **none**: batch only; the full input is needed before output.
- **License**
  - ✅ **Commercial-friendly**: code and weights are both under permissive licenses (MIT, Apache-2.0, BSD, CC-BY-4.0, or the permissive OpenMDW-1.1).
  - ⚠️ **Restricted**: non-commercial, revenue-capped, GPL/copyleft, a custom license with extra conditions, or unclear licensing. Read the linked license before commercial use.

## Speech-to-text (STT)

| Model | Source | Params | Est. RAM | WER (bench) | Streaming | Latency | License | Hardware |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Nemotron 3.5 ASR Streaming 0.6B** | [HF nvidia/nemotron-3.5-asr-streaming-0.6b](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) | 600M | ~4 GB at batch 32¹ | 8.43% at 80 ms / 6.93% at 1.12 s chunks (OpenASR avg, English-only sibling) | **true** (cache-aware FastConformer RNN-T) | Chunks of 80 ms to 1.12 s, set at inference | OpenMDW-1.1 ✅ | NVIDIA GPU (NeMo/Riva); ONNX builds exist, and sherpa-onnx documents the English-only sibling |
| **Kyutai STT 1B en/fr** | [HF kyutai/stt-1b-en_fr](https://huggingface.co/kyutai/stt-1b-en_fr) · [GitHub delayed-streams-modeling](https://github.com/kyutai-labs/delayed-streams-modeling) | ~1B (989M BF16 in checkpoint) | ~3.0 GB est. (BF16 weights 2.0 GB + Mimi codec 0.39 GB, + 25%) | Not published for 1B; paper's DSM-ASR figure is 6.4% (OpenASR, 2.6B-class model) | **true** (delayed streams) | 0.5 s fixed delay | Code MIT (Python) / Apache-2.0 (Rust); weights CC-BY-4.0 ✅ | GPU (64 streams on one L40S, Rust server); Mac via MLX |
| **Voxtral Mini 4B Realtime 2602** | [HF mistralai/Voxtral-Mini-4B-Realtime-2602](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) | ~4B (4.43B BF16 in checkpoint) | ~11 GB est. (BF16 + 25%); card: single GPU with ≥ 16 GB | Switchboard 11.65%, CHiME-4 10.50%, FLEURS en 4.90% (480 ms delay) | **true** (causal encoder + sliding-window LM) | Delay of 80 ms to 2.4 s; 480 ms recommended | Apache-2.0 ✅ | GPU ≥ 16 GB, vLLM |
| **Moonshine v2 streaming** (Tiny / Small / Medium) | [GitHub moonshine-ai/moonshine](https://github.com/moonshine-ai/moonshine) | 34M / 123M / 245M | < 1 GB | 12.00 / 7.84 / 6.65% (OpenASR) | **true** (sliding-window encoder) | 50 / 148 / 258 ms on an Apple M3 | MIT ✅ | CPU or Apple Silicon |
| **Parakeet Realtime EOU 120M** | [HF nvidia/parakeet_realtime_eou_120m-v1](https://huggingface.co/nvidia/parakeet_realtime_eou_120m-v1) | 120M | ~0.6 GB est. (.nemo file 460 MB + 25%) | 9.30% avg (OpenASR, 160 ms streaming, model card)² | **true** (cache-aware FastConformer RNN-T), with end-of-utterance `<EOU>` token | 80–160 ms; EOU detection 160 ms median / 320 ms p95 | NVIDIA Open Model License ✅ | NVIDIA GPU (NeMo 2.5.3+) |
| **Qwen3-ASR 1.7B** | [GitHub QwenLM/Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR) · [HF Qwen/Qwen3-ASR-1.7B](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) | 1.7B (2.35B in checkpoint) | ~5.9 GB est. (BF16 + 25%) | Coval overall 2.4%; streaming LibriSpeech 1.95 / 4.51; OpenASR 6.15 | **pseudo** (re-decodes 2 s chunks with prefix rollback) | Coval time to first token 766 ms (hosted) | Apache-2.0 ✅ | GPU, vLLM; no batching in streaming mode |
| **Parakeet Unified EN 0.6B** | [HF nvidia/parakeet-unified-en-0.6b](https://huggingface.co/nvidia/parakeet-unified-en-0.6b) | 600M | ~3.1 GB est. (.nemo file 2.47 GB + 25%) | OpenASR avg: 5.91 offline; 6.29 at 1.12 s; 7.35 at 240 ms; 8.44 at 160 ms | **pseudo** (buffered streaming only; left context recomputed each chunk) | 160 ms minimum; 160 ms to 2.08 s configurable | NVIDIA Open Model License ("ready for commercial/non-commercial use") ✅ | NVIDIA GPU (NeMo 2.7.3) |
| **Cohere Transcribe 2** (2B / Nano 450M) | [HF CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) · [Nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) | 2.15B / 456M | ~5.4 GB est. / ~1.1 GB est. (BF16 + 25%) | 4.39 (2B, OpenASR 7 public sets); Nano: Cohere reports 5.22 (7 public sets) / 5.77 (all 9) | **none** (card: "No native streaming") | n/a | Apache-2.0 ✅ | GPU; GGUF builds for CPU, MLX on Apple silicon |

**Languages (for Canadian English and French):**
- Nemotron 3.5 ASR Streaming: 40 locales, including fr-CA.
- Kyutai STT 1B: English and French.
- Voxtral Realtime: 13, including French.
- Qwen3-ASR: 52, including French.
- Moonshine v2 streaming, Parakeet Unified EN and Parakeet Realtime EOU: English only.
- Cohere Transcribe 2: 14, including English and French.

**Excluded or only pseudo-streaming:** OpenAI Whisper, faster-whisper and whisper.cpp only re-transcribe a sliding window (pseudo, about 3.3 s latency). Moshi is a speech-to-speech model, not a transcriber.

## Commercial benchmark: Deepgram

| Model | Latency | Phone / noisy WER | Price per minute (streaming) | Self-hosted |
| --- | --- | --- | --- | --- |
| **Deepgram Flux** (built for voice agents, with end-of-turn detection) | Coval time to first token 475 ms; Artificial Analysis first partial ~0.019 s after end of speech; Deepgram claims ~260 ms end-of-turn | WildASR: phone codec 7.9%, clipped 18.4%, clean 5.3% | $0.0065 pay-as-you-go (promo, was $0.0077); $0.0057 Growth | Enterprise plan only |
| **Deepgram Nova-3** (has en-CA and fr-CA) | Coval time to first token 973 ms | WildASR: phone codec 7.3%, clipped 15.1%; Coval overall 5.4% | $0.0048 pay-as-you-go (promo); $0.0042 Growth; keyterm prompting +$0.0013 | Enterprise plan only |

The Coval latencies were measured on hosted endpoints, so compare them with each other rather than with what you'd get on your own machines. Deepgram's latency and accuracy claims are Deepgram's own.

## Text-to-speech (TTS)

| Model | Source | Params | Est. RAM | Streaming | License | Hardware | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Kyutai Pocket TTS** | [GitHub kyutai-labs/pocket-tts](https://github.com/kyutai-labs/pocket-tts) | 100M | 450 MB runtime (published); 234 MB int8 | **true** (README: "Audio streaming", ~200 ms to first audio chunk) | Code MIT; weights CC-BY-4.0 ✅ | CPU (2 cores, ~6× real time on a MacBook Air M4) | Voice cloning, 7 languages |
| **Qwen3-TTS** (0.6B / 1.7B) | [GitHub QwenLM/Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) · [HF 1.7B-Base](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base) | 0.6B: 915M in checkpoint; 1.7B: 1.93B in checkpoint | 0.6B: ~2.3 GB est.; 1.7B: ~4.8 GB est. (BF16 + 25%) | **true** (README: dual-track streaming; first audio packet as low as 97 ms) | Apache-2.0 ✅ | GPU recommended | 3 s cloning, voice design, 10 languages incl. English and French. vLLM-Omni currently serves offline only |
| **Zyphra ZONOS3-Mini** | [GitHub Zyphra/ZONOS3-Mini](https://github.com/Zyphra/ZONOS3-Mini) · [HF Zyphra/ZONOS3-Mini](https://huggingface.co/Zyphra/ZONOS3-Mini) | 800M MoE total, ~100M active; 886M in LM checkpoint | ~2.2 GB est. for LM (BF16 + 25%); codec is separate | **true** (`stream: true` returns audio progressively from an incremental causal decoder) | Repo MIT; weights Apache-2.0 ✅ | CPU, CUDA, Metal, Vulkan (ggml); WebGPU in browser | Zero-shot cloning, 43 languages, 44.1 kHz output |
| **F5-TTS** | [GitHub SWivid/F5-TTS](https://github.com/SWivid/F5-TTS) · [HF SWivid/F5-TTS](https://huggingface.co/SWivid/F5-TTS) | 337M | ~1.7 GB est. (FP32 + 25%) | **pseudo** (synthesizes each text chunk in full, then slices the finished waveform into pieces) | Code MIT; weights CC-BY-NC ⚠️ | GPU (Triton/TensorRT-LLM runtime) | Zero-shot cloning, flow matching |
| **VoxCPM2** | [GitHub OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM) · [HF openbmb/VoxCPM2](https://huggingface.co/openbmb/VoxCPM2) | 2.29B | ~8 GB VRAM (published, model card) | **true** (`generate_streaming` API; vLLM-Omni streaming chunk delivery) | Apache-2.0 ✅ | GPU (~8 GB); GGUF/ONNX builds for CPU | 30 languages, voice design, 48 kHz output |
| **fish-speech Drama 3** | [GitHub fishaudio/fish-speech](https://github.com/fishaudio/fish-speech) · [HF fishaudio/drama-3](https://huggingface.co/fishaudio/drama-3) | 35.9B MoE total, 3B active | ~52 GB est. (stored mixed FP8/BF16 weights 39.6 GB + codec 1.9 GB, + 25%) | **true** (README: streaming for long dialogues and long speech)³ | Fish Audio Community License (non-commercial; commercial only under USD 500k annual revenue) ⚠️ | Large GPU (the earlier S2-Pro streaming figure was measured on one H200) | Expressive, cloning, local editing |
| **Piper** (medium voice) | [GitHub OHF-Voice/piper1-gpl](https://github.com/OHF-Voice/piper1-gpl) · [voices](https://huggingface.co/rhasspy/piper-voices) | 15.7M (en_US-lessac-medium ONNX) | ~0.08 GB est. (FP32 + 25%) | **true** in libpiper with a split encoder/decoder voice (chunked decode); otherwise one chunk per sentence | Code GPL-3.0; each voice has its own dataset license ⚠️ | CPU / edge | Fast, fixed voices; used by Home Assistant, NVDA and Asterisk voice-agent projects. Maintainers wanted |
| **Kokoro-82M** | [GitHub hexgrad/kokoro](https://github.com/hexgrad/kokoro) · [HF hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) | 81.8M | ~0.4 GB est. (FP32 + 25%) | **pseudo** (pipeline yields one finished chunk per text split) | Apache-2.0 ✅ | CPU | Fixed voices, no cloning, 24 kHz output |
| **GPT-SoVITS** | [GitHub bilibili/GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) · [HF lj1995/GPT-SoVITS](https://huggingface.co/lj1995/GPT-SoVITS) | ~130M core (GPT 77.6M + SoVITS 52.9M); v5 SoVITS generator 383M | ~0.3 GB est. core; ~1.4 GB with feature models | **true** (API v2 `streaming_mode` 2/3 and `gpt_streaming` return audio chunk by chunk) | MIT ✅ | GPU preferred; runs on CPU (RTF 0.526 on an M4, v2 ProPlus) | Few-shot cloning (5 s zero-shot, 1 min fine-tune), web UI |

## Telephony notes

- **8 kHz μ-law input.** Phone lines carry 8 kHz μ-law audio, but these STT models expect 16 kHz. Decode the μ-law and resample to 16 kHz before inference. TTS output is usually 24–48 kHz, so it has to be downsampled to 8 kHz μ-law on the way back to the caller.
- **Clipping hurts Nemotron.** In Coval's WildASR noisy-audio tests, Nemotron 3.5 ASR Streaming lost 29.4 WER points on clipped audio (a caller who is too loud). Check how your telephony path handles loud callers, and consider a limiter.
- **Models trained on telephone speech.** Kyutai STT 1B en/fr was fine-tuned on the Fisher corpus (2,000 hours of English telephone conversations) plus proprietary English and French data. Parakeet Unified EN and Parakeet Realtime EOU also list Fisher in their training data, and Parakeet Unified adds Switchboard. Voxtral Realtime publishes a Switchboard result (11.65% at 480 ms).
- **Fine-tuning tip.** NVIDIA says that for Nemotron 3.5 ASR, 10 to 50 hours of accurately transcribed domain audio gives measurable WER gains on target vocabulary, and 20 to 100 hours typically suffices for accent adaptation. That makes a fine-tune on your own recorded calls realistic.
- **Turn-taking.** Parakeet Realtime EOU emits an `<EOU>` token, and Kyutai STT 1B has a semantic VAD. Both help decide when the caller has finished speaking. Deepgram Flux does this out of the box as a hosted service.
- **Current picks for a Canadian English phone agent** (from the 2026-12-09 streaming research):
  1. **Nemotron 3.5 ASR Streaming 0.6B** on one GPU. True cache-aware streaming with 80 ms to 1.12 s chunks, official fr-CA support, and a commercial-OK license. Risks: the clipping weakness above, and resampling from 8 kHz.
  2. **Kyutai STT 1B en/fr.** English and French in one model, fine-tuned on telephone conversations, a fixed 0.5 s delay, semantic VAD, and a Mac option through MLX. No published WER for this exact model.
  3. **Qwen3-ASR 1.7B.** The most accurate and noise-tolerant in independent tests (Coval overall 2.4%), Apache-2.0, includes French. But its streaming is pseudo (2 s chunk re-decode with rollback), so interim words can change, and it needs a GPU.
  - **CPU or Mac mini only:** Moonshine v2 Medium (English only, MIT).
  - **Hosted fallback:** Deepgram Flux, for turn-taking that works out of the box. Deepgram self-hosting is Enterprise only.
  - Apart from Moonshine, none of the open models publish their own 8 kHz call-center results, so a short pilot on your own call audio should decide.

## Sources

**Model cards and repos**
- [nvidia/nemotron-3.5-asr-streaming-0.6b](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) (OpenMDW-1.1, 40 locales incl. fr-CA)
- [kyutai/stt-1b-en_fr](https://huggingface.co/kyutai/stt-1b-en_fr) and [kyutai-labs/delayed-streams-modeling](https://github.com/kyutai-labs/delayed-streams-modeling) (Fisher fine-tuning, L40S 64 streams, MLX)
- [mistralai/Voxtral-Mini-4B-Realtime-2602](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602)
- [moonshine-ai/moonshine](https://github.com/moonshine-ai/moonshine)
- [nvidia/parakeet_realtime_eou_120m-v1](https://huggingface.co/nvidia/parakeet_realtime_eou_120m-v1) (9.30% avg WER at 160 ms; EOU latency)
- [nvidia/parakeet-unified-en-0.6b](https://huggingface.co/nvidia/parakeet-unified-en-0.6b) (buffered streaming; WER by latency)
- [QwenLM/Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR)
- [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)
- TTS: [Pocket TTS](https://github.com/kyutai-labs/pocket-tts), [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS), [ZONOS3-Mini](https://github.com/Zyphra/ZONOS3-Mini), [F5-TTS](https://github.com/SWivid/F5-TTS), [VoxCPM](https://github.com/OpenBMB/VoxCPM), [fish-speech](https://github.com/fishaudio/fish-speech), [Piper streaming doc](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/STREAMING.md), [Kokoro](https://github.com/hexgrad/kokoro), [GPT-SoVITS API v2](https://github.com/bilibili/GPT-SoVITS/blob/main/api_v2.py)
- [General tracker: winning-voice-models.md](https://github.com/roadius2/Interesting-repos/blob/main/winning-voice-models.md) (params, RAM estimates and licenses for the TTS rows and Cohere, Qwen3-ASR)

**Benchmarks and pricing**
- [Open ASR Leaderboard (Papers with Code mirror)](https://paperswithcode.co/benchmark/open-asr-leaderboard)
- [Coval benchmarks: Nova 3](https://benchmarks.coval.ai/models/nova-3) (time to first token: Nova-3 973 ms, Flux 475 ms; Coval overall WER)
- [Coval: Best Speech-to-Text for Noisy Audio](https://www.coval.ai/blog/best-speech-to-text-for-noisy-audio/) (WildASR conditions: phone codec, clipped)
- [Artificial Analysis: AA-WER Streaming](https://artificialanalysis.ai/articles/new-streaming-speech-to-text-benchmark-aa-wer-streaming)
- [Deepgram pricing](https://deepgram.com/pricing)
- [NVIDIA: fine-tuning data needs for Nemotron 3.5 ASR](https://perspectives.nvidia.com/nemotron-speech/task/faq/how-much-training-data-do-i-need-to-fine-tune-a-multilingual-streaming-asr-model/)

**Footnotes**
1. **Nemotron ~4 GB at batch 32** comes from the 2026-12-09 streaming research; not found on the model card when checked on 2026-12-09.
2. **Parakeet Realtime EOU 120M**: the earlier research said "WER not published", but the model card has a benchmark table with 9.30% average WER at 160 ms streaming. The table uses the card's figure.
3. **fish-speech Drama 3**: the README mentions streaming for long content, but the "~100 ms to first audio" figure is listed under the previous S2-Pro model.

## 2026-12-11: Canadian French (Québécois) speech-to-text

- **Whisper Large v3 and Large v3 Turbo.** OpenAI Whisper Large v3 scored 8.4% WER and Whisper Large v3 Turbo scored 8.2% WER on Quebec French speech recognition datasets (Bast and Charb dev/test sets), per an August 2026 arXiv study benchmarking multilingual models on Québec French.
- **Québécois fine-tune.** A community fine-tune of Whisper Large v3 Turbo for Canadian French (Québécois) on Hugging Face, [ele-sage/whisper-large-v3-turbo-fr-quebecois](https://huggingface.co/ele-sage/whisper-large-v3-turbo-fr-quebecois), reaches 6.65% WER on its validation set; trained on formal political speech and crowdsourced data. The 6.65% WER is a validation-set figure, not directly comparable to the Bast/Charb numbers.
- **Parakeet TDT v3.** Stock NVIDIA Parakeet TDT v3 ranked last of 20 systems in a November 2026 French benchmark on real interview audio, and no Canadian French Parakeet fine-tune was found.
- **Conclusion.** For Canadian French, use Whisper (ideally the Québécois fine-tune) rather than Parakeet, despite Parakeet's speed advantage.

## 2026-12-11: Local speech enhancement / noise suppression models for Parakeet pipelines

- **DeepFilterNet3.** DeepFilterNet3 is the quality pick for full-band 48 kHz noise suppression. It has about 40 ms latency and runs at roughly a fifth of real time on one CPU core. It handles non-stationary noise, such as voices and clatter, best. It scored 3.05 PESQ on an 824-clip benchmark, versus 2.46 for the best RNNoise build.
- **DeepFilterNet3 caveat.** One analysis found DeepFilterNet can raise WER by about 20% with Whisper because it smears speech. A/B test it against raw Parakeet on Canadian English telephony audio before committing. It requires 48 kHz input, and its GRU state must persist across chunks.
- **RNNoise.** RNNoise is the lightweight live-path option. It's 85 KB, has about 10 ms latency and runs on a Raspberry Pi. It's excellent on steady noise such as fans and AC, but only moderate on complex or moving noise. It can drop clean-speech quality from 4.64 to about 3.9 PESQ on some clips. It's already one line to enable in pipecat (RTF 0.027).
- **DTLN.** DTLN is a middle ground, with ONNX and TFLite export paths.
- **MossFormer2.** MossFormer2 is an option for speech over room noise. It runs at about a fifth of real time and is about 400 MB.
- **Recommendation.** Start with RNNoise for the live path, layer DeepFilterNet3 on the recorded side, and measure whether Parakeet's error rate actually drops.

## 2026-12-11: DeepFilterNet 3 CPU and deployment notes

- **Performance.** The real-time factor is about 0.034, so one core handles about 29x real time. For headroom, plan on about 20 streams per core. The GRU hidden state must persist per stream. That only needs a cheap per-call state object. The model has about 2.1 to 2.3 million parameters, with a few hundred MB for weights and buffers.
- **Hardware.** Single-core clock speed matters most for the streaming path, because the GRU state stays hot on one core. Apple M4 does a frame in 0.27 ms, using under 3% of one core. Intel i7-10750H took 0.72 ms per frame on average. An i7-13700T cleaned a minute of audio in about 5 seconds, roughly 12x real time. Apple Silicon MLX and Core ML ports push the work to the GPU or the Neural Engine. M5 Pro reached RTF 0.028 on the GPU versus 0.036 on the CPU. The Core ML build runs the neural net on the Apple Neural Engine and the DSP on the CPU. For server boxes, the sweet spot is a high-clock Zen 5 or Zen 6 EPYC, or a recent Intel Xeon, with strong single-core throughput. More cores just pack in more parallel streams.
- **Integration.** It sits as preprocessing before Parakeet: it takes a 48 kHz stream and outputs clean 16 kHz mono. In pipecat it's a drop-in frame processor between audio input and the NeMo STT service. A Rust library and a prebuilt deep-filter binary are available to avoid Python overhead.
- **WER findings.** In a study on non-speech noise, ASR WER dropped from 16.7% to 12.7%, a 24% relative improvement. On background-speaker cross-talk, Parakeet v2 alone hit 23% WER. DeepFilterNet 3 only halved background-voice words (548 to 282) while doubling main-speaker deletions (88 to 184).
- **Takeaway.** For ambient noise, DeepFilterNet 3 plus Parakeet is a strong combo. For cross-talk, use a target-speaker extractor such as VoxLock instead.

## 2026-12-30: MiniCPM-o 5.5 — full-duplex omni-modal agent model

[MiniCPM-o 5.5](https://huggingface.co/openbmb/MiniCPM-o-5_5) is an end-to-end speech-to-speech omni-modal model from OpenBMB, designed for real-time full-duplex conversational agents (not a pure transcriber). It can see, listen, and speak simultaneously while reasoning and calling tools.

- **Architecture.** 35B-A3B MoE (35B total parameters, ~3B active per forward pass), per the 5.5 model card. The card does not publish a component breakdown. (The earlier MiniCPM-o 4.5, a dense ~9B model, used SigLIP ViT, Whisper Medium encoder, Qwen3-8B backbone, and a ~0.3B speech decoder; it is unclear how much of that carries over to 5.5's MoE architecture.) The model is end-to-end, not a cascade.
- **Modalities.** Video and audio input → text, speech, and tool calls output. It continuously perceives live streams while generating speech responses.
- **Full-duplex and streaming.** Native full-duplex via the Omni-Flow framework, which uses time-division multiplexing with 1-second streaming chunks. The model can speak, listen, and act in parallel, with built-in support for interruption/barge-in. It can also initiate proactive responses without an explicit user trigger.
- **Latency (5.5 card).** P95 frame-level decision latency reduced from 2.28 s to 0.88 s with Lookahead Expert Scheduling 2.0 (LES 2.0). No sub-500 ms first-token latency figure is published for the speech path.
- **Languages.** The 5.5 model card does not explicitly list supported languages. The shipped examples include Chinese and English reference audio files; **French is not mentioned** anywhere in the card or README.
- **ASR benchmarks (from the MiniCPM-o 4.5 tech report, arXiv:2604.27393).** LibriSpeech test-clean 1.4% WER, test-other 2.8% WER; GigaSpeech 8.5% WER; VoxPopuli V1-En 6.2% WER; AISHELL-1 0.9% CER, AISHELL-2 2.5% CER. These are turn-based simplex numbers, not full-duplex streaming.
- **TTS benchmarks (MiniCPM-o 4.5).** SeedTTS Test-ZH 0.86% CER / 74.5 SIM-o; SeedTTS Test-EN 2.38% WER / 64.9 SIM-o; LongTTS EN 3.37% WER, ZH 6.58% CER; Expresso 29.8, ESD 82.1 (emotion/style control).
- **Full-duplex benchmarks (MiniCPM-o 5.5).** Omni-StreamingEval 76.6; FDB v1.5 86.4; FDB v3 60.0. Outperforms Doubao-Seed-Realtime-1.0 (61.5), GPT-Live-1 (80.1), and Gemini 4 Live (59.0) on full-duplex interaction metrics.
- **Hardware and deployment (5.5 card).** Memory footprint reduced by 82% (42.4 → 7.58 GiB) with INT4 quantization and LES 2.0 optimizations, demonstrated on M4 iPad. Quantized formats: GGUF, GPTQ, AWQ. Inference frameworks: llama.cpp-omni, vLLM-Omni, SGLang-Omni, plus Transformers. Hardware adaptations exist for Huawei Ascend, Intel, and MetaX. (For reference, MiniCPM-o 4.5's llama.cpp-omni INT4 on RTX 4090 achieved RTF 0.21 and 11 GB memory per the 4.5 tech report; comparable 5.5 figures are not published.)
- **Voice cloning.** Yes, via reference audio in the system prompt (`tts_prompt_audio`).
- **Audio format.** 16 kHz mono input (must upsample from 8 kHz telephony); 24 kHz output (must downsample to 8 kHz μ-law).
- **License.** Apache-2.0 for code and weights. Commercial use is allowed.
- **Links.** [Hugging Face openbmb/MiniCPM-o-5_5](https://huggingface.co/openbmb/MiniCPM-o-5_5) · [GitHub OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) · [Tech report (MiniCPM-o 4.5) arXiv:2604.27393](https://arxiv.org/abs/2604.27393)

**Fit assessment for 400-line Canadian telephony (en-CA/fr-CA, 8 kHz, commercial, self-hosted):**

MiniCPM-o 5.5 is **not a good fit** for the target deployment:

1. **No stated French support.** The model card lists only Chinese and English examples; French (and especially Canadian French) is not mentioned, and that is a hard requirement.
2. **High latency for telephony.** P95 decision latency of 0.88 s is above the sub-500 ms target typical for phone agents. Turn-taking may feel sluggish compared to dedicated streaming STT models.
3. **Concurrency scaling is unclear.** No published figures for 400 concurrent streams. The 35B total parameter count (even with ~3B active) and the need for a speech decoder per session make high concurrency on a Mac Mini M5 Pro unlikely without aggressive quantization and batching.
4. **It is an agent, not a transcriber.** MiniCPM-o 5.5 is designed as an end-to-end conversational agent that reasons and speaks, not as a drop-in STT for a cascade pipeline. Integrating it into a traditional STT → LLM → TTS telephony stack would require significant rearchitecting.

The full-duplex and tool-calling capabilities are interesting for future voice-agent architectures, and the Apache-2.0 license is favorable. If French support is confirmed or added and sub-second latency improves, it could become a compelling option for end-to-end agents that bypass the cascade entirely. For now, with no stated French support, it does not meet the Canadian bilingual requirement.

*Added 2026-12-30*
