Turkic language with quite variable accents from different regions

### Datasets

   * CommonVoice
   * UzbekVoice https://huggingface.co/datasets/DavronSherbaev/uzbekvoice
   * ISSAI UZ
   * Fleurs
   * https://huggingface.co/islomov/datasets  (youtube, podcasts, it)
   * https://huggingface.co/datasets/k2speech/FeruzaSpeech
   * https://huggingface.co/instinct-org/collections - some loosely organized data
   * https://huggingface.co/datasets/OvozifyLabs/asr_evaluate_set - evaluation dataset with Telegram messages
   * https://huggingface.co/datasets/openbank-uz/youtube_transcriptions - large autotranscribed dataset (300k rows, gemini transcribed)
   * https://huggingface.co/datasets/Abduqayum/Uzbek-STT-Dataset-780h - dataset from the above, gemini transribed

## Notable models

   * https://huggingface.co/islomov/rubaistt_v2_medium (whisper medium, recommended)
   * https://huggingface.co/ai-sage/GigaAM-Multilingual
   * Vosk (ok model for the size)
   * https://huggingface.co/rifkat/uzbek-stt-v2 (good wav2vec with LM)
   * https://huggingface.co/Kotib/uzbek_stt_v1 (another whisper)
   * https://huggingface.co/nvidia/stt_uz_fastconformer_hybrid_large_pc (fast conformer)
   * Omnilingual 7B V2 https://github.com/facebookresearch/omnilingual-asr
   * MMS 1B + Rifkat LM (above) https://github.com/facebookresearch/fairseq/tree/main/examples/mms
   * https://huggingface.co/collections/navai-uz/navai-whisper-collection - Whisper models from Navai https://navai.pro
   * https://huggingface.co/uzinfocom-edu-ai/asr-uz-fastconformer-large - fastconformer (cv + issai + uzvoice + islomov)
   * https://huggingface.co/Abduqayum/whisper-uzbek-medium-callcenter - whisper with callcenter augmentation
   * https://huggingface.co/baisalovar/Tynda-ASR-uz
   * https://github.com/dkaraush/tinyasr
   * ROVER (tinyasr + giga_multi_v2 + whisper_islomov + giga_large + whisper_kotc + vosk + rifkat)

## TTS

  * https://huggingface.co/islomov/gapi-uz-gapiring-v1
  * https://huggingface.co/uzlm/sayro-tts-1.7B

## Smart Turn

  * https://huggingface.co/gurinbaev/smart-turn-uz

## WER

| Model                       |    CV | Digits | Fleurs | ISSAI | ISSAI Rare | Feruza |  Ovozify | Average |
|-----------------------------|------:|-------:|--------:|-------:|------------:|--------:|------:|-------:|
| Vosk Small 0.24             | 13.59 |  42.42 |   27.34 |  13.94 |       24.19 |   17.99 | 57.81 | 28.85  |
| Vosk 0.60 Streaming         |  9.74 |  25.80 |   17.67 |  15.42 |       35.11 |    7.71 | 48.34 | 20.78  |
| MMS1B + LM                  | 17.24 |  80.06 |   23.39 |  28.18 |       43.70 |       – |     – |        |  
| Omnilingual LLM 7B V2       | 20.74 |  57.92 |   16.90 |  29.30 |       45.44 |       – |     – |        |
| Rifkat STT v2 (wav2vec + LM)|  6.46 |  28.02 |   20.03 |   7.74 |       21.75 |    8.89 | 44.44 | 19.26  |
| Nvidia FastConformer        |  8.86 |  57.49 |   15.10 |  14.37 |       28.85 |    6.61 | 54.56 | 26.17  |
| Nvidia FastConformer Uzinfocom | 9.18 | 41.93 |   14.10 |  14.07 |     30.45 |    6.71 | 36.02 |  20.34  |
| Whisper Medium Kotib        |  8.92 |   9.74 |    7.72 |  14.05 |       33.42 |    5.93 | 22.04 | 11.40  |
| Whisper Medium Rubai        |  8.52 |  10.03 |    4.74*|   12.06 |       31.73 |    6.65 | 24.58 | 11.10 |
| Whisper Medium Navai        |  7.28 |  25.95 |   7.64  |   9.21 |       24.42 |    7.64 | 46.06 |  18.55 |
| GigaAM Multilingual         |  7.24 |  46.79 |   11.96 |   11.30 |       29.58 |    6.58 | 23.17 | 17.84 |
| GigaAM Multilingual Large   |  5.52 |  38.95 |    8.82 |   8.77 |       26.40 |    5.93 | 20.82 |  14.80 |
| **GigaAM Multilingual V2**  |  4.29 |  22.65 |    6.23 |   7.18 |       22.04 |    5.31 | 18.71 | 10.73 |
| Tinyasr                     |  6.42 |  10.29 |   10.61 |  11.64 |       29.58 |    5.27 | 18.97 | 10.53 |
| **Rover**                   |**3.99**|**7.98**|**5.30**|**6.29**|    **19.39**| **4.95**|**17.95**| **7.76** |

* Likely Rubai Fleurs results are cheating, test included into training
