# On-Device EMG Gesture Recognition for Spinal Cord Injury Patients

**Master's Thesis · M.Sc. Data Science · Friedrich-Alexander-Universität Erlangen-Nürnberg (2026)**
Department Artificial Intelligence in Biomedical Engineering, Professorship for Neuromuscular Physiology and Neural Interfacing

*Full title: Empowering Autonomy in Spinal Cord Injury Patients: Design and Implementation of a Patient-only Interface for EMG-based Decoding of Hand Movements*

---

## The problem

For people with spinal cord injury (SCI), losing hand function limits independence in daily life. Surface EMG can still pick up residual muscle activity and turn it into a control signal, but existing systems usually need an expert for sensor setup, calibration and classifier training. That makes them hard to use outside a lab.

This thesis asks two questions:

1. Can the whole workflow (recording training data, training a personal classifier and using it in real time) be done by the user alone?
2. How does recognition change as more gestures are added, and which gestures stay reliable?

## What I built

A self-contained **Android app built with Unity (C#)**, connected to a 32-channel **OTB Muovi+** high-density sEMG sensor. Everything runs on the phone with no laptop, cloud or internet connection.

```
Muovi+ sensor (32 ch, 2000 Hz) ──TCP──► Android app
   │
   ├─ Buffering        thread-safe frame buffer, connection monitoring
   ├─ Filtering        20 Hz high-pass → 50 Hz notch → 400 Hz low-pass (IIR)
   ├─ Windowing        250 ms windows, 50% overlap (new prediction every 125 ms)
   ├─ Features         194-dim vector: 190 temporal log-RMS + 4 spatial quarter-RMS
   ├─ Normalisation    z-score with training-set statistics
   ├─ Classifier       MLP 194 → 128 (ReLU) → softmax, trained on the device
   └─ Smoothing        majority vote over the last 20 predictions
```

**Training on the device:** Adam optimiser, He initialisation, up to 50 epochs with early stopping (patience 8), gradient clipping and a stratified 80/20 split. Training takes 9–28 s on average, depending on the number of gestures.

**Built-in quality checks:** the app warns the user about sensor disconnection (no frame for 500 ms), dead electrodes, streaming stalls and weak contractions (compared with the user's own Rest baseline and earlier repetitions). After each session it shows per-gesture results, so the user can see which gestures need more training.

## Study design

- 15 participants, within-subject design
- 4 nested gesture sets: **3, 5, 7 and 9 gestures** (Rest, Thumb, Index, Middle, Ring, Pinky, Power Grasp, 2-Finger Pinch, 3-Finger Pinch)
- 6 training repetitions and 5 test repetitions per gesture (5 s hold, 3 s rest)
- Statistics in Python (Pingouin): Friedman test, Wilcoxon signed-rank with Holm correction, rank-biserial effect sizes, Spearman and repeated-measures correlation, UMAP for feature-space analysis

## Results

| Gestures | Mean online accuracy | Chance level | Mean latency | Training time |
|---|---|---|---|---|
| 3 | **91.5%** (SD 5.4) | 33.3% | 175 ms | 9.2 s |
| 5 | **71.7%** (SD 8.0) | 20.0% | 563 ms | 16.7 s |
| 7 | **61.0%** (SD 8.4) | 14.3% | 587 ms | 21.4 s |
| 9 | **54.3%** (SD 9.1) | 11.1% | 714 ms | 28.4 s |

**Key findings**

- **All participants completed the workflow on their own**: recording, on-device training and real-time use.
- **Accuracy drops as gestures are added** (Friedman χ²(3) = 40.76, p < 0.001; all pairwise tests significant), but stays well above chance for every gesture set.
- **The drop is gesture-specific.** Rest (F1 0.79) and Power Grasp (F1 0.77) stay reliable, while finger and pinch gestures are confused most often (for example, 3-Finger Pinch is classified as 2-Finger Pinch in 14.9% of cases).
- **More training data helps.** With 9 gestures, held-out accuracy rose from 57.0% (1 repetition) to 76.6% (6 repetitions), with no plateau yet.
- **Fresh recordings beat reused ones.** When expanding the gesture set, re-recording all gestures was 7–14 percentage points more accurate than reusing earlier recordings (all p < 0.001).
- **Usability was rated positively:** SUS 83.7 (SD 14.2).

## Figures

<!-- Add exported figures from the thesis to a figures/ folder -->
| Accuracy across gesture sets | Confusion matrix (9 gestures) |
|---|---|
| ![Accuracy](figures/accuracy_vocabulary.png) | ![Confusion matrix](figures/confusion_matrix_9.png) |

| App: post-session results | Learning curve |
|---|---|
| ![App](figures/app_results.png) | ![Learning curve](figures/learning_curve.png) |

## Limitations

The study was run with healthy participants under controlled conditions. It shows technical feasibility, not clinical effectiveness or long-term home use by people with SCI. Validation with the intended population is the next step.

## Future work

- Evaluation with people with SCI
- Adaptive training that asks for more recordings only for gestures that are still unreliable
- Controlled test of live signal-quality feedback

## Acknowledgments

Supervised by Prof. Dr. Alessandro Del Vecchio and Prof. Dr.-Ing. Dietmar Fey, with advisor Dominik I. Braun. Thanks to all study participants.

*No participant data is included in this repository.*
