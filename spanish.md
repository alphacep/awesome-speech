## WER

|                           | Calls  | MLS   | MTedX   |Fleurs|
|---------------------------|--------|-------|---------|------|
|         Vosk 0.42         | 32.0   | 5.5   |   10.3  |  4.7 |
|         Vosk 0.42 Private | 24.5   | 7.7   |   13.2  |  6.6 |
|         Parakeet v3       | 27.8   | 4.1   |   12.0  |  3.5 |
|         Kroko ES 128L     | 27.9   | 3.9   |    8.1  |  3.7 |
|         Cohere 2B 2026 03 | 30.0   | 2.3   |    6.3  |  3.5 |
|         Qwen3 1.7B        | 26.0   | 3.9   |    7.0  |  2.9 |
|         Whisper3 Turbo    | 30.9   | 3.5   |    6.7  |  2.9 |
|         TheWhisper3 Turbo | 25.2   | 2.4   |  5.8    |  2.9 |
|    Moonshine Base Spanish | 35.4   | 5.0   |  9.3    |  4.2 |
|         Tinyasr           | 34.07  | 6.03  |  9.72   | 5.01 |
|         Rover             | 20.6   | 2.3   |  5.7    |  2.4 |

Rover = Vosk + Kroko + Parakeet + Qwen3 + Cohere + Thewhisper

Rover is not a model. It combines the transcripts of the listed systems
by word-level voting (NIST ROVER, Fiscus 1997).

## Test sets

  * Calls - telephone speech; the source of this test set isn't documented
  * MLS - Multilingual LibriSpeech, read audiobooks <https://www.openslr.org/94/>
  * MTedX - Multilingual TEDx, recorded talks <https://www.openslr.org/100/>
  * Fleurs - read Wikipedia sentences <https://huggingface.co/datasets/google/fleurs>


## Some extra leaderboards

<https://huggingface.co/spaces/idsudd/open_asr_leaderboard_cl> - Chilean Spanish

<https://huggingface.co/datasets/astroza/es-cl-asr-test-only-full> - Dataset
