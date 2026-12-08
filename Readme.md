# XingChen-UniFE Supplementary Evaluation

ICASSP 2027 · Paper 7697

[Updated results](#updated-results) · [Additional experiments](#additional-experiments) · [Experimental details](#experimental-details)

## Updated results

We found a bug in target speaker extraction (TSE) training that sometimes paired a target utterance with enrollment speech from a different speaker. We corrected the pairing and retrained UniTok and XingChen-UniFE. Tables 1–4 report results for these updated checkpoints on TSE and general speech restoration (GSR). We used the released UniSE and LLaSE-G1 checkpoints wherever those baselines appear.

In Tables 1 and 2, H-Codec encodes and decodes the clean target speech. This row provides a codec reference and is excluded from the system rankings. Bold indicates the best score among the systems compared in each column. Arrows indicate whether higher or lower values are better.

### Table 1. TSE without background noise on Libri2Mix `mix-clean`

| System              |    PESQ ↑ | STOI (%) ↑ | DNSMOS OVRL ↑ |   UTMOS ↑ |      SBS ↑ |      LPS ↑ |  Spk Sim ↑ | WER (%) ↓ |
| ------------------- | --------: | ---------: | ------------: | --------: | ---------: | ---------: | ---------: | --------: |
| H-Codec resynthesis |     3.002 |      94.07 |         3.298 |     4.092 |     0.9578 |     0.9674 |     0.9817 |      2.08 |
| LLaSE-G1            |     1.127 |      66.81 |         3.004 |     2.760 |     0.7740 |     0.6540 |     0.9002 |     32.91 |
| UniSE               |     1.666 |      84.18 |     **4.070** | **4.160** |     0.8818 |     0.8137 |     0.9467 |     19.59 |
| UniTok              |     2.253 |      89.56 |         3.343 |     4.118 |     0.9145 |     0.9019 |     0.9678 |     13.46 |
| XingChen-UniFE      | **2.450** |  **91.20** |         3.306 |     4.118 | **0.9309** | **0.9345** | **0.9728** |  **7.52** |

### Table 2. TSE with background noise on Libri2Mix `mix-both`

| System              |    PESQ ↑ | STOI (%) ↑ | DNSMOS OVRL ↑ |   UTMOS ↑ |      SBS ↑ |      LPS ↑ |  Spk Sim ↑ | WER (%) ↓ |
| ------------------- | --------: | ---------: | ------------: | --------: | ---------: | ---------: | ---------: | --------: |
| H-Codec resynthesis |     3.002 |      94.07 |         3.298 |     4.092 |     0.9578 |     0.9674 |     0.9817 |      2.08 |
| LLaSE-G1            |     1.091 |      61.04 |         2.944 |     2.548 |     0.7080 |     0.4560 |     0.8711 |     58.04 |
| UniSE               |     1.377 |      76.63 |         3.343 |     4.116 |     0.8152 |     0.6196 |     0.9250 |     48.84 |
| UniTok              |     1.773 |      85.01 |     **3.358** | **4.135** |     0.8638 |     0.7653 |     0.9528 |     31.40 |
| XingChen-UniFE      | **1.930** |  **87.27** |         3.307 |     4.122 | **0.8899** | **0.8456** | **0.9618** | **19.13** |

### Table 3. Single-speaker denoising on Libri2Mix `mix-single`

| System         |    PESQ ↑ | STOI (%) ↑ | DNSMOS OVRL ↑ |   UTMOS ↑ |      SBS ↑ |      LPS ↑ |  Spk Sim ↑ | WER (%) ↓ |
| -------------- | --------: | ---------: | ------------: | --------: | ---------: | ---------: | ---------: | --------: |
| LLaSE-G1       |     1.218 |      74.23 |         2.984 |     3.231 |     0.8348 |     0.8227 |     0.9280 |     14.31 |
| UniSE          |     1.683 |      87.47 |         3.309 |     4.161 |     0.8842 |     0.8686 |     0.9462 |     15.41 |
| UniTok         |     2.057 |      89.79 |     **3.371** | **4.170** |     0.8973 |     0.8861 |     0.9572 |     13.49 |
| XingChen-UniFE | **2.180** |  **90.79** |         3.328 |     4.152 | **0.9186** | **0.9358** | **0.9672** |  **7.52** |

### Table 4. GSR on the controlled test suite

Each cell reports LPS (↑) / word error rate (WER, %, ↓). For WER, we used Qwen3-ASR 1.7B transcriptions of the clean targets as references. We treated each Chinese character as one word and used word-level tokenization for English. Each condition contains 125 utterances. Mixed combines the six individual distortions. The final column is the unweighted mean across all seven GSR conditions.

| System         |                 Noise |               Reverb |         Interference |            Bandwidth |             Clipping |          Packet loss |                 Mixed |                  Avg. |
| -------------- | --------------------: | -------------------: | -------------------: | -------------------: | -------------------: | -------------------: | --------------------: | --------------------: |
| UniSE          |         0.754 / 21.75 |        0.833 / 11.12 |         0.884 / 7.11 |        0.846 / 10.20 |         0.873 / 6.42 |        0.814 / 13.43 |         0.335 / 89.10 |         0.763 / 22.73 |
| UniTok         |         0.784 / 16.30 |         0.844 / 8.34 |         0.891 / 5.60 |         0.852 / 9.20 |         0.884 / 5.34 |        0.840 / 10.99 |         0.467 / 69.70 |         0.795 / 17.92 |
| XingChen-UniFE | **0.827** / **10.93** | **0.853** / **5.91** | **0.907** / **5.43** | **0.879** / **5.63** | **0.898** / **4.15** | **0.859** / **8.77** | **0.562** / **54.76** | **0.826** / **13.65** |

## Additional experiments

### Table 5. Continuous- and discrete-domain systems on Libri2Mix `mix-single`

We evaluated BSRNN and TF-GridNet using the URGENT Challenge checkpoints and SGMSE+ using the checkpoint released by its authors. The discrete-domain systems are the same as in Table 3. Bold and underlining mark the best and second-best scores, respectively, excluding the clean-target H-Codec reference.

| System              | Modeling domain | Model type     |           PESQ ↑ |       STOI (%) ↑ |    DNSMOS OVRL ↑ |          UTMOS ↑ |             SBS ↑ |             LPS ↑ |         Spk Sim ↑ |       WER (%) ↓ |
| ------------------- | --------------- | -------------- | ---------------: | ---------------: | ---------------: | ---------------: | ----------------: | ----------------: | ----------------: | --------------: |
| H-Codec resynthesis | —               | —              |            3.002 |            94.07 |            3.298 |            4.092 |            0.9578 |            0.9674 |            0.9817 |            2.08 |
| BSRNN               | Continuous      | Discriminative |            2.063 | <ins>91.94</ins> |            3.051 |            3.557 |        **0.9208** |        **0.9469** |        **0.9717** |        **4.50** |
| TF-GridNet          | Continuous      | Discriminative |        **2.395** |        **92.68** |            3.182 |            3.636 |            0.9105 | <ins>0.9364</ins> | <ins>0.9704</ins> | <ins>5.83</ins> |
| SGMSE+              | Continuous      | Generative     |            1.567 |            72.96 |            3.272 |            3.600 |            0.8351 |            0.7888 |            0.9386 |           24.69 |
| LLaSE-G1            | Discrete        | Generative     |            1.218 |            74.23 |            2.984 |            3.231 |            0.8348 |            0.8227 |            0.9280 |           14.31 |
| UniSE               | Discrete        | Generative     |            1.683 |            87.47 |            3.309 | <ins>4.161</ins> |            0.8842 |            0.8686 |            0.9462 |           15.41 |
| UniTok              | Discrete        | Generative     |            2.057 |            89.79 |        **3.371** |        **4.170** |            0.8973 |            0.8861 |            0.9572 |           13.49 |
| XingChen-UniFE      | Discrete        | Generative     | <ins>2.180</ins> |            90.79 | <ins>3.328</ins> |            4.152 | <ins>0.9186</ins> |            0.9358 |            0.9672 |            7.52 |

### Table 6. Input encoder ablations on TSE

The full encoder fuses features from the complex STFT acoustic branch and the WavLM semantic branch using bidirectional cross-attention. The acoustic-only variants use either the real and imaginary (RI) components of the STFT or its magnitude (Mag). The semantic-only variant removes the acoustic branch. The concatenation variant retains both branches and replaces cross-attention with feature concatenation. Table 4 and Fig. 3 of the submitted paper examine the branches, spectral inputs, and fusion methods on restoration tasks.

With background noise, WER was 19.13% for the full encoder and 27.70% for concatenation. Without background noise, the corresponding rates were 7.52% and 11.66%.

#### Libri2Mix `mix-clean`

| System                     |    PESQ ↑ | STOI (%) ↑ | DNSMOS OVRL ↑ |   UTMOS ↑ |      SBS ↑ |      LPS ↑ |  Spk Sim ↑ | WER (%) ↓ |
| -------------------------- | --------: | ---------: | ------------: | --------: | ---------: | ---------: | ---------: | --------: |
| XingChen-UniFE             | **2.450** |  **91.20** |         3.306 |     4.118 | **0.9309** | **0.9345** | **0.9728** |  **7.52** |
| Acoustic branch only (RI)  |     2.006 |      87.21 |         3.333 |     4.099 |     0.8967 |     0.8485 |     0.9546 |     17.53 |
| Acoustic branch only (Mag) |     1.648 |      80.06 |         3.336 |     4.017 |     0.8536 |     0.7189 |     0.9456 |     33.67 |
| Semantic branch only       |     1.816 |      87.52 |     **3.338** | **4.142** |     0.9139 |     0.8919 |     0.9682 |     11.54 |
| Concatenation              |     2.263 |      89.34 |         3.331 |     4.117 |     0.9180 |     0.9018 |     0.9682 |     11.66 |

#### Libri2Mix `mix-both`

| System                     |    PESQ ↑ | STOI (%) ↑ | DNSMOS OVRL ↑ |   UTMOS ↑ |      SBS ↑ |      LPS ↑ |  Spk Sim ↑ | WER (%) ↓ |
| -------------------------- | --------: | ---------: | ------------: | --------: | ---------: | ---------: | ---------: | --------: |
| XingChen-UniFE             | **1.930** |  **87.27** |         3.307 |     4.122 | **0.8899** | **0.8456** | **0.9618** | **19.13** |
| Acoustic branch only (RI)  |     1.558 |      81.32 |         3.344 |     4.079 |     0.8409 |     0.6857 |     0.9367 |     41.78 |
| Acoustic branch only (Mag) |     1.384 |      73.71 |         3.343 |     4.010 |     0.8020 |     0.5591 |     0.9264 |     58.45 |
| Semantic branch only       |     1.489 |      82.01 |     **3.348** | **4.157** |     0.8624 |     0.7536 |     0.9560 |     32.61 |
| Concatenation              |     1.767 |      84.43 |         3.332 |     4.106 |     0.8682 |     0.7798 |     0.9539 |     27.70 |

### Table 7. Input encoder ablations on GSR

The variants are defined in Table 6. Each cell reports LPS (↑) / WER (%, ↓), following the protocol in Table 4. Bold indicates the best value for each metric at the precision shown. Across the seven conditions, the full encoder had the highest mean LPS (0.826) and the lowest mean WER (13.65%). Concatenation had a lower WER on speaker interference and clipping.

| System                     |                 Noise |           Reverb |         Interference |            Bandwidth |         Clipping |          Packet loss |                 Mixed |                  Avg. |
| -------------------------- | --------------------: | ---------------: | -------------------: | -------------------: | ---------------: | -------------------: | --------------------: | --------------------: |
| XingChen-UniFE             | **0.827** / **10.93** | 0.853 / **5.91** |     **0.907** / 5.43 | **0.879** / **5.63** | **0.898** / 4.15 | **0.859** / **8.77** | **0.562** / **54.76** | **0.826** / **13.65** |
| Acoustic branch only (RI)  |         0.790 / 18.27 |     0.839 / 8.02 |         0.898 / 6.34 |         0.855 / 8.47 |     0.885 / 5.41 |        0.828 / 11.74 |         0.489 / 66.64 |         0.798 / 17.84 |
| Acoustic branch only (Mag) |         0.774 / 19.48 |     0.824 / 8.66 |         0.885 / 6.90 |        0.830 / 10.77 |     0.877 / 6.20 |        0.801 / 14.22 |         0.408 / 80.56 |         0.771 / 20.97 |
| Semantic branch only       |         0.798 / 16.78 |     0.847 / 6.45 |         0.900 / 5.78 |         0.866 / 6.78 |     0.891 / 4.83 |        0.844 / 10.27 |         0.411 / 76.38 |         0.794 / 18.18 |
| Concatenation              |         0.812 / 13.52 | **0.859** / 6.27 | **0.907** / **5.32** |         0.861 / 6.94 | 0.892 / **4.08** |         0.848 / 9.82 |         0.507 / 65.52 |         0.812 / 15.92 |

## Experimental details

### Evaluation datasets

**Libri2Mix.** We used the official test set and excluded its speakers, utterances, and noise files from training. The `mix-single` split contains one speaker with background noise. Both `mix-clean` and `mix-both` contain competing speech, and `mix-both` also includes background noise.

**Controlled GSR test set.** Tables 4 and 7 cover seven GSR conditions with 125 target utterances each (875 total). The utterances came from LibriSpeech, Magic Data–RAMC, MUSAN Speech, and MagicData. Each was approximately 4–10 seconds long at 16 kHz. Table 8 lists the settings for each condition.

#### Table 8. Controlled GSR evaluation settings

| Condition                       | Utterances | SNR (dB) | SIR (dB) |
| ------------------------------- | ---------: | -------: | -------: |
| Denoising                       |        125 | −5 to 15 |        — |
| Dereverberation                 |        125 |        — |        — |
| Interfering-speaker suppression |        125 |        — | 15 to 25 |
| Bandwidth limitation            |        125 |        — |        — |
| Clipping                        |        125 |        — |        — |
| Packet loss                     |        125 |        — |        — |
| Combined distortions            |        125 | −5 to 15 | 15 to 25 |

#### Codec and compound wind distortions

We excluded both codec distortion and compound wind distortion from training and evaluated them on a separate set of 250 clean–degraded pairs, 125 per condition. The 250 distinct clean utterances were 4–10 seconds long at 16 kHz and came from LibriSpeech, Magic Data–RAMC, MUSAN Speech, MagicData, and the DNS Challenge clean-speech corpus. Results appear in Table 3 of the submitted paper.

For each codec test pair, we encoded and decoded the clean utterance using a randomly selected codec and quality setting. We resampled the decoded waveform to 16 kHz when needed and trimmed or padded it to the original length.

| Codec                  | Pairs | Quality settings                                             |
| ---------------------- | ----: | ------------------------------------------------------------ |
| MP3 (libmp3lame)       |    35 | Integer qscale from 1 to 9                                   |
| Ogg Vorbis (libvorbis) |    37 | Integer qscale from 1 to 9                                   |
| Ogg Opus (libopus)     |    53 | VBR with target rates of 16, 30, 44, 58, 72, 86, 100, 114, and 128 kbps |

For the compound wind condition, we used the airflow-dependent generator of Mirabilii et al. [1] to synthesize 10,000 mono wind clips offline (15 seconds each, 16 kHz). We generated random airflow profiles and sampled the gustiness parameter uniformly between 3 and 10.

For each utterance, we cropped a random wind segment to the speech duration. Using active-segment RMS levels, we scaled the wind to a target SNR sampled uniformly between −10 and 10 dB. We used the scaled wind as the sidechain input to an FFmpeg compressor acting on the clean speech, then added the same wind to the compressed speech. Clipping was applied with probability 0.75 and affected 101 of the 125 test pairs.

| Parameter                              | Simulation setting                 |
| -------------------------------------- | ---------------------------------- |
| Sidechain threshold (linear amplitude) | 0.10–0.30                          |
| Compression ratio                      | 1:1–20:1                           |
| Attack time                            | 5–100 ms                           |
| Release time                           | 5–100 ms                           |
| Sidechain gain                         | 0.8–1.2                            |
| Clipping threshold scale               | 0.85–1.0 times the mixture extrema |

### Training setup

We simulated degradations on the fly and used 3–15-second training clips at 16 kHz. In the corrected TSE training procedure, each enrollment clip was a five-second excerpt from a different utterance by the target speaker.

The submitted training recipe used AdamW with a batch size of 64 for 400,000 steps, a Noam learning-rate schedule, and 4,000 warm-up steps. WavLM-Base-Plus and H-Codec were frozen during training.

#### Table 9. Training distortion probabilities and parameters

SNR denotes signal-to-noise ratio and SIR denotes signal-to-interference ratio.

| Distortion                | Probability | Hyperparameters                                              |
| ------------------------- | ----------: | ------------------------------------------------------------ |
| Additive noise            |         0.8 | SNR ∈ [−15, 20] dB                                           |
| Reverberation             |         0.3 | —                                                            |
| Clipping                  |         0.3 | Lower quantile ∈ [0.0, 0.1], upper quantile ∈ [0.9, 1.0]     |
| Bandwidth limitation      |         0.3 | Resampling rates `fs_new` ∈ {4,000, 8,000} Hz, nominal bandwidths {2, 4} kHz, resampler `soxr_hq` |
| Packet loss               |         0.3 | Packet duration 20 ms, loss rate ∈ [0.05, 0.25], maximum consecutive lost packets 10 |
| Interfering speaker (GSR) |         0.2 | SIR ∈ [15, 25] dB                                            |
| Interfering speaker (TSE) |           — | SIR ∈ [−5, 5] dB                                             |

### Evaluation metrics

PESQ estimates speech quality and STOI estimates intelligibility, both using clean reference speech. DNSMOS OVRL and UTMOS estimate perceived quality directly from the evaluated signal. We report STOI and WER as percentages.

| Metric                               | Scoring method                                               |
| ------------------------------------ | ------------------------------------------------------------ |
| SBS (SpeechBERTScore)                | Compares hidden representations from layer 14 of WavLM-Large (`microsoft/wavlm-large`). |
| LPS (Levenshtein phoneme similarity) | Extracts phoneme sequences with `wav2vec2-lv-60-espeak-cv-ft` and compares them using Levenshtein distance. |
| Spk Sim (speaker similarity)         | Computes cosine similarity between X-vector embeddings from `microsoft/wavlm-base-plus-sv`. |
| WER (word error rate)                | For Libri2Mix, we used Whisper large-v3 with the language set to English. For controlled GSR (Tables 4 and 7), we used Qwen3-ASR 1.7B and treated each Chinese character as one word when computing WER. English was tokenized by word. |

## References

**[1]** D. Mirabilii, A. Lodermeyer, F. Czwielong, S. Becker, and E. A. P. Habets, “Simulating Wind Noise with Airflow Speed-Dependent Characteristics,” in *Proc. International Workshop on Acoustic Signal Enhancement (IWAENC)*, Bamberg, Germany, 2022.

