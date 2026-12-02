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

  | Model                          |    CV | Digits | Fleurs | ISSAI | ISSAI Rare | Feruza | Ovozify | Average |                                                                                                
     |--------------------------------|------:|-------:|-------:|------:|-----------:|-------:|--------:|--------:|
     | Vosk Small 0.24                | 13.59 |  42.42 |  27.34 | 13.94 |      24.19 |  17.99 |   57.81 |   28.85 |
     | Vosk 0.60 Streaming            |  9.74 |  25.80 |  17.67 | 15.42 |      35.11 |   7.71 |   48.34 |   20.78 |
     | MMS1B + LM                     | 17.14 |  68.61 |  22.76 | 28.10 |      43.73 |      – |       – |         |
     | Omnilingual LLM 7B V2          | 20.74 |  57.92 |  16.90 | 29.30 |      45.44 |      – |       – |         |
     | Rifkat STT v2 (wav2vec + LM)   |  6.46 |  22.94 |  20.03 |  7.74 |      21.75 |   8.89 |   44.44 |   18.42 |
     | Nvidia FastConformer           |  8.84 |  56.72 |  15.10 | 14.34 |      28.85 |   7.59 |   54.56 |   26.19 |
     | Nvidia FastConformer Uzinfocom |  9.18 |  27.50 |  14.10 | 14.07 |      30.45 |   8.36 |   36.02 |   18.20 |
     | Whisper Medium Kotib           |  8.91 |   8.02 |   7.72 | 14.05 |      33.42 |   5.93 |   22.04 |   11.11 |
     | Whisper Medium Rubai           |  8.50 |   9.95 | **4.73** | 12.06 |      31.73 |   6.65 |   24.58 |   11.08 |
     | Whisper Medium Navai           |  7.28 |  25.91 |  15.18 |  9.86 |      25.56 |   7.64 |   46.06 |   18.65 |
     | GigaAM Multilingual            |  7.24 |  31.74 |  11.96 | 11.30 |      29.58 |   6.58 |   23.17 |   15.33 |
     | GigaAM Multilingual Large      |  5.52 |  25.09 |   8.82 |  8.77 |      26.40 |   5.93 |   20.82 |   12.49 |
     | **GigaAM Multilingual V2**     |  4.30 |  10.35 |   6.23 |  7.18 |      22.04 |   5.31 |   18.71 |    8.68 |
     | Tinyasr                        |  6.42 |  10.05 |  10.61 | 11.64 |      29.58 |   5.27 |   18.97 |   10.49 |
     | **Rover**                      |**4.28**| **7.37** |  5.22 |**6.84**|    **21.51**| **4.97**| **17.81**| **7.75** |                                                                                  

* Likely Rubai Fleurs results are cheating, test included into training
