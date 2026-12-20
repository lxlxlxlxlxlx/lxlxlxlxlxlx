### Speech recognition and language model experiments

I study where speech and language models fail and test fixes against matched controls. Each repository includes its measurements, its limitations and the code behind them.

| Project | Question | Result |
|---|---|---|
| [llm-prefill-risk](https://github.com/lxlxlxlxlxlx/llm-prefill-risk) | Can a model signal missing evidence before it answers? | **I conceived this project, designed [C6c](https://github.com/lxlxlxlxlxlx/llm-prefill-risk#how-i-trained-c6c) and trained it on 701 examples** using frozen Qwen3-1.7B hidden states. It ranked 192 of 200 SQuAD passage pairs correctly, but its original cutoff missed every unsupported two-hop prompt. |
| [whisper-acoustic-evidence](https://github.com/lxlxlxlxlxlx/whisper-acoustic-evidence) | Can Whisper stop writing words that nobody said? | Local acoustic decoding cut invented words at erased positions from 17/32 to 9/32 and left 199/199 ordinary-speech outputs unchanged. [Listen](https://lxlxlxlxlxlx.github.io/whisper-acoustic-evidence/) |
| [medical-asr-benchmark](https://github.com/lxlxlxlxlxlx/medical-asr-benchmark) | How do recognizers compare on medical speech, and under load? | 16 systems on the same 333 minutes of audio, plus 45,024 timed requests on one GPU. |
| [whisper-local-alternatives](https://github.com/lxlxlxlxlxlx/whisper-local-alternatives) | Can a decoder show useful second choices where it is unsure? | On 91 meeting clips, 28 received a suggestion that would lower the error count, at 1.325 times greedy decoding time. |
