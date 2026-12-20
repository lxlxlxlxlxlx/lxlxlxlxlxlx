### Speech recognition and language model experiments

I study where speech and language models fail and test fixes against matched controls. Each repository includes its measurements, its limitations and the code behind them.

| Project | Question | Result |
|---|---|---|
| [llm-prefill-risk](https://github.com/lxlxlxlxlxlx/llm-prefill-risk) | Can a language model tell, before it answers, that evidence is missing? | A frozen probe ranked 192 of 200 natural passage pairs correctly. On a harder two-hop task it ranked 344 of 384 correctly but flagged none of the missing-evidence prompts at its original cutoff. |
| [whisper-acoustic-evidence](https://github.com/lxlxlxlxlxlx/whisper-acoustic-evidence) | Can Whisper stop writing words that nobody said? | Local acoustic decoding cut invented words at erased positions from 17/32 to 9/32 and left 199/199 ordinary-speech outputs unchanged. [Listen](https://lxlxlxlxlxlx.github.io/whisper-acoustic-evidence/) |
| [medical-asr-benchmark](https://github.com/lxlxlxlxlxlx/medical-asr-benchmark) | How do recognizers compare on medical speech, and under load? | 16 systems on the same 333 minutes of audio, plus 45,024 timed requests on one GPU. |
| [whisper-local-alternatives](https://github.com/lxlxlxlxlxlx/whisper-local-alternatives) | Can a decoder show useful second choices where it is unsure? | On 91 meeting clips, 28 received a suggestion that would lower the error count, at 1.325 times greedy decoding time. |
