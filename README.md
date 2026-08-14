### mo adel

voice ai engineer. i run realtime voice agents in production and build the speech models underneath them.

- wrote `livekit-plugins-ultravox`, merged upstream in [livekit/agents#2992](https://github.com/livekit/agents/pull/2992). ~82% of the original plugin code is still in production 11 months and 84 commits later. [docs](https://docs.livekit.io/agents/models/realtime/plugins/ultravox/) · [pypi](https://pypi.org/project/livekit-plugins-ultravox/)
- day job: production voice fleet for a US healthcare provider on livekit cloud. hundreds of recorded clinical sessions weekly. mostly failure-mode work: STT liveness watchdogs, SIP retry semantics, capture-side audio quality.
- speech models: egyptian arabic ASR and TTS. whisper fine-tunes and a ~72h dataset on [hugging face](https://huggingface.co/MAdel121).
- current experiment: a paralinguistic side-channel for cascaded voice agents → [Paralinguistic-Aware-Voice-Agent](https://github.com/moadel321/Paralinguistic-Aware-Voice-Agent)

2024: cascaded ASR-LLM-TTS POCs · 2025: pipecat, SIP telephony, livekit, first whisper fine-tunes · 2026: production fleet reliability + causal-encoder distillation
