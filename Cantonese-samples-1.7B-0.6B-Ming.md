# Cantonese samples: 1.7B, 0.6B and Ming

Five short sentences, each read by three models: **hk-cantonese-cc0 1.7B (v0.0.5)**, **hk-cantonese-cc0 0.6B (v0.0.1 pre-release)** and **Ming-3.0-tts-0.5B, Cantonese dialect mode (dialect=cantonese)**. Each card shows the sentence once, with the intended Hong Kong Cantonese Jyutping under every character. The links under it are the three readings, in the card's column order. GitHub plays a FLAC link in the browser or downloads it.

One draw per line. This shows what each model did once on these sentences; it is not a ranking.

## s01

![s01: 未幫佢改名喎](assets/s01-card.png)

[hk-cantonese-cc0 1.7B (v0.0.5)](assets/s01-hk-cantonese-cc0-1.7B-v0.0.5.flac) (3.0 s) · [hk-cantonese-cc0 0.6B (v0.0.1 pre-release)](assets/s01-hk-cantonese-cc0-0.6B-v0.0.1.flac) (2.2 s) · [Ming-3.0-tts-0.5B, Cantonese dialect mode (dialect=cantonese)](assets/s01-ming-3.0-tts-0.5B-cantonese.flac) (2.4 s)

## s02

![s02: 阿媽煲咗人參雞湯。](assets/s02-card.png)

[hk-cantonese-cc0 1.7B (v0.0.5)](assets/s02-hk-cantonese-cc0-1.7B-v0.0.5.flac) (3.2 s) · [hk-cantonese-cc0 0.6B (v0.0.1 pre-release)](assets/s02-hk-cantonese-cc0-0.6B-v0.0.1.flac) (2.5 s) · [Ming-3.0-tts-0.5B, Cantonese dialect mode (dialect=cantonese)](assets/s02-ming-3.0-tts-0.5B-cantonese.flac) (3.6 s)

## s03

![s03: 呢件又涼過頭喇吓話？](assets/s03-card.png)

[hk-cantonese-cc0 1.7B (v0.0.5)](assets/s03-hk-cantonese-cc0-1.7B-v0.0.5.flac) (3.2 s) · [hk-cantonese-cc0 0.6B (v0.0.1 pre-release)](assets/s03-hk-cantonese-cc0-0.6B-v0.0.1.flac) (2.6 s) · [Ming-3.0-tts-0.5B, Cantonese dialect mode (dialect=cantonese)](assets/s03-ming-3.0-tts-0.5B-cantonese.flac) (3.2 s)

*話 corrected from the dictionary's waa6 to the sentence-final waa2 (waa6-2).*

## s04

![s04: 我姑丈下個月嚟香港探我哋。](assets/s04-card.png)

[hk-cantonese-cc0 1.7B (v0.0.5)](assets/s04-hk-cantonese-cc0-1.7B-v0.0.5.flac) (5.0 s) · [hk-cantonese-cc0 0.6B (v0.0.1 pre-release)](assets/s04-hk-cantonese-cc0-0.6B-v0.0.1.flac) (3.6 s) · [Ming-3.0-tts-0.5B, Cantonese dialect mode (dialect=cantonese)](assets/s04-ming-3.0-tts-0.5B-cantonese.flac) (4.0 s)

## s05

![s05: 有啲上司平時對於下屬做得唔好嘅地方唔聲唔聲，等到年尾寫評估嘅時候，先一次過爆出嚟](assets/s05-card.png)

[hk-cantonese-cc0 1.7B (v0.0.5)](assets/s05-hk-cantonese-cc0-1.7B-v0.0.5.flac) (11.6 s) · [hk-cantonese-cc0 0.6B (v0.0.1 pre-release)](assets/s05-hk-cantonese-cc0-0.6B-v0.0.1.flac) (10.6 s) · [Ming-3.0-tts-0.5B, Cantonese dialect mode (dialect=cantonese)](assets/s05-ming-3.0-tts-0.5B-cantonese.flac) (8.4 s)

## How these were made

* hk-cantonese-cc0 1.7B (v0.0.5): the released 1.7B fine-tune of Qwen3-TTS, voice hk_voice_343.
* hk-cantonese-cc0 0.6B (v0.0.1 pre-release): the 0.6B fine-tune of Qwen3-TTS, voice hk_voice_343.
* For both, these are the same files already published under samples/ on Hugging Face
  (jmtl/hk-cantonese-cc0-qwen3-tts-0.6B), unchanged.
* Ming-3.0-tts-0.5B (dialect mode): inclusionAI's Ming-3.0-tts-0.5B, the q8_0 GGUF from
  audio-cpp/Ming-3.0-TTS-0.5B-GGUF, run with audio.cpp (github.com/0xShug0/audio.cpp, commit 4dd866ba, audiocpp_cli,
  family ming3_tts) on CPU, 4 threads. Task: voice clone with the dialect template, dialect "cantonese" (the 0.5B's
  value for Cantonese; Ming's tiny model lists the same mode as 广粤话). No reference transcript, so the reference
  supplies speaker identity only. The command, per sentence:

  ```
    audiocpp_cli --family ming3_tts --task clon --backend cpu --threads 4 --model ming-3.0-tts-0.5b-q8_0.gguf
      --voice-ref reference.wav --request-option template_name=dialect --request-option dialect=cantonese
      --request-option seed=<seed> --seed <seed> --batch-text-dir <one .txt holding the sentence> --out-dir <dir>
  ```

* Reference clip for Ming: a 1.7B v0.0.5 reading (4.2 s) of a different sentence, not one of these five, so Ming
  speaks in the same voice as the 1.7B and the comparison is about pronunciation and accent, not voice. No real
  person's recording was used.
* One draw per sentence, no re-draws, no cherry-picking. Each sentence uses one fixed seed, the same number for all
  three models (it does not make them comparable draws; it only makes each render repeatable).
* Ming outputs 44.1 kHz. Its clips were edge-trimmed (silence at each end capped at 1 s) and downsampled to 24 kHz
  so all three are 24 kHz, 16-bit, mono FLAC. Our two models already render at 24 kHz and their clips are unchanged.
* Speed: on a desktop CPU (Intel Core i9-12900K, 4 threads) Ming generated at about 3 s of compute per second of
  audio (real-time factor about 3), plus about 5 s to load the model and encode the reference; peak memory about 3.4 GB.

## Read with care

* One draw per line, five lines. This shows what each model did once on these sentences. It is not a ranking.
* Ming's dialect mode was trained on mainland Cantonese data; whether it matches Hong Kong Cantonese is what this page lets you hear. Our models target Hong Kong Cantonese.
* The LiteRT (Android) build of Ming lacks the reference-audio path its dialect mode needs, so these clips show the
  desktop model, not what that Android build would produce.
* The Jyutping on the cards is the intended Hong Kong Cantonese reading, checked by hand. It says what the text
  should say, not what any model said.

## Licences

* hk-cantonese-cc0 1.7B and 0.6B: Apache-2.0 (fine-tunes of the Apache-2.0 Qwen3-TTS base models).
* Ming-3.0-tts-0.5B: MIT (inclusionAI). audio.cpp: MIT.
* The sentences are from Mozilla Common Voice (CC0). The audio is model output only.
