## WER

|                           | Calls  | CORAA   | CV      |  Fleurs |
|---------------------------|--------|---------|---------|---------|
|         Vosk Small 0.3    | 69.2   | 68.9    |   32.5  |   22.2  |
|         Vosk FB v0.0.1    | 70.1   | 54.2    |   37.1  |   17.2  |
|         Vosk 0.18 Private | 28.9   | 67.8    |   41.6  |   27.0  |
|         Parakeet V3       | 32.2   | 26.6    |    6.6  |   5.1   |
|         Whisper V3 Turbo  | 34.2   | 30.5    |    5.9  |   4.4   |
| Whisper V3 Large My North | 24.2   | 25.2    |    5.2  |   5.9   |
|         Kroko PT 128L     | 28.2   | 24.2    |    3.7  |   5.4   |
|         FunASR Nano       | 148.7  | 87.1    |   24.4  |   20.3  |
|         Cohere 03-2026    | 26.2   | 25.8    |    3.7  |   4.6   | 
|         Qwen3 1.7B        | 28.1   | 25.6    |    5.5  |   4.3   | 
|         Parakeeet Ultra   | 29.3   | 26.0    |    6.2  |   4.4   | 
|  Whisper V3 Turbo TheStage| 27.73  | 26.66   |    2.82 |   3.66  |
| GigaAM Multilingual V2    | 33.37  | 13.56   |    4.04 |   6.19  |
|         Tinyasr           | 37.43  | 29.94   |    8.37 |   7.63  |
|         Rover             | 21.57  | 20.23   |    2.93 |   3.56  |

Rover = Kroko + Cohere + Parakeet + Vosk (calls) or Kroko + Cohere + Parakeet + Qwen + Whisper NC (other) + Whisper Thesage

## Models to try

 * <https://huggingface.co/lgris/w2v_pretrained_podcasts_large> (needs good LM)

## Other datasets to try

  * MTEDX <https://www.openslr.org/100/>
  * Granary <https://huggingface.co/datasets/nvidia/Granary> (mostly includes Voxpopuli for Portuguese)
  * Voxpopuli (audio unlabelled but Granary seem to have labels)
  * <https://huggingface.co/datasets/disco-eth/EuroSpeech>
  * <https://huggingface.co/datasets/TigreGotico/FalaBracarense_splits>
  * <https://huggingface.co/datasets/FBK-MT/Speech-MASSIVE>
  * <https://huggingface.co/datasets/falabrasil/cetuc>
  * <https://huggingface.co/datasets/espnet/yodas2> - huge Portuguese dataset
  * <https://huggingface.co/datasets/PolyAI/minds14>

    
  * <https://huggingface.co/datasets/opedromartins/ASR-datasets-ptbr> - everything preprocessed

## Notable people and organizations on HF

  * <https://huggingface.co/Jarbas>  our friend Casimiro from <https://huggingface.co/TigreGotico>
  * <https://huggingface.co/yuriyvnv> from <https://huggingface.co/my-north-ai> - trains Whisper mostly with sytnthetic data
  * <https://huggingface.co/lgris> - training wav2vec
  * <https://huggingface.co/falabrasil>
  * <https://huggingface.co/laudite-ufg>
