---
title: Open Attention & Activity Test
description: A free, browser-based 20-minute one-back continuous performance test with optional webcam head-motion tracking, modelled on the published description of QbTest. Not diagnostic, no norms, and nothing leaves your device.
tags:
  - tools
  - cpt
  - qbtest
  - measurement
---

QbTest is a 20-minute computer task with a camera that watches a reflector on your forehead. It's sold as an objective ADHD measure, and a single administration here cost **$500**. The task itself is simple and published in outline, and the motion tracking can be approximated with an ordinary webcam. This page does both, for free, in your browser.

It is **not** QbTest. It isn't affiliated with Qbtech and doesn't use their software or norms. That difference matters, and it's covered under "What this can't do" below.

<p style="text-align:right;font-size:0.85em;margin-bottom:0.3em"><a href="attention-test.htm" target="_blank">Open full-screen ↗ (recommended for the real run)</a></p>

<iframe src="attention-test.htm" title="Open Attention & Activity Test" allow="camera; fullscreen; screen-wake-lock" allowfullscreen style="width:100%;height:85vh;min-height:640px;border:1px solid var(--lightgray);border-radius:8px;background:var(--light);"></iframe>

<p style="font-size:0.85em;opacity:0.7;margin-top:-0.5em">Not rendering, or the camera won't start? <a href="attention-test.htm" target="_blank">Open the test full-screen →</a></p>

## The task

A shape appears every two seconds: a red circle, red square, blue circle or blue square. Press the space bar, or tap, whenever the shape is **identical to the one just before it**, meaning the same shape *and* the same colour. Don't respond to anything else. QbTest uses this same one-back structure ([Hult et al., 2018](https://link.springer.com/article/10.1186/s12993-018-0143-x); [Frontiers in Psychiatry, 2020](https://www.frontiersin.org/journals/psychiatry/articles/10.3389/fpsyt.2020.00216/full)).

| Parameter | Value here |
|---|---|
| Paradigm | One-back identical-pair continuous performance test |
| Stimulus duration / onset interval | 200 ms / 2000 ms |
| Targets | 25% of trials |
| Full run | 600 trials, 20 minutes (5- and 10-minute runs for practice) |
| Anticipatory response | Any response under 100 ms |

Qbtech's exact timings are in a proprietary manual. These values follow the public descriptions and standard continuous performance test (CPT) conventions.

## What it measures, side by side

| QbTest reports | This test reports | How close |
|---|---|---|
| Omission errors, reaction time (RT), RT variability (second half) | Omissions, mean/median RT, RT SD and coefficient of variation, d′, plus the same for the second half and for each quarter | Equivalent constructs |
| Commission errors, normalised commissions, anticipatory responses | Commissions, commissions on "lures" (items sharing colour or shape), anticipatory responses, extra presses | Equivalent constructs |
| Time active (>1 cm/s), distance, area, microevents, motion simplicity | Time active (>1 cm/s, or above the measured noise floor if that's higher), distance, area (1 cm² cells visited), movement bouts, a head-path plot | Approximate: webcam face tracking, not an infrared marker; microevents (>1 mm) and motion simplicity aren't attempted |
| **Q-scores** vs an age- and sex-matched reference group, cut-off 1.5 (≈ 93rd percentile) | **None** | Not reproducible: see below |

## What this can't do

- **There are no norms.** A QbTest report converts raw scores to Q-scores against a reference sample, and that comparison is most of what the $500 buys. This tool has no reference sample, so it can't tell you whether your numbers are unusual. It can tell you what they were, and whether they change from run to run.
- **It isn't a diagnosis, and neither is QbTest.** Continuous performance tests are sensitive but not specific. Pooled sensitivity is about 0.75 and specificity about 0.71 (Arrondo 2024), and *"multiple disorders can result in impaired performance on a CPT"* (Riccio & Reynolds 2001). Reaction-time variability is the most robust of the findings, yet Kofler et al. found *"RT variability is not specific to ADHD."* See [[dimensions/measurement|the measurement note]] for the full case. Anxiety, sleep debt, low mood, caffeine and plain boredom all move these numbers.
- **Browser timing is coarser.** Onsets are accurate to about one display frame (about 16 ms at 60 Hz), and keyboards add latency of their own. This adds a roughly constant offset to RT and has little effect on variability. Compare runs only on the same device.
- **Webcam motion is coarser.** Head position is the midpoint between the eyes from an on-device face detector, scaled by assuming 6.3 cm between the pupils. Calibration measures your setup's jitter and raises the "active" threshold above it. Leaning towards or away from the camera isn't captured.

## Using it well

1. Use the full 20 minutes. Lapses of vigilance show up late, which is why the commercial test reports second-half measures.
2. Use a physical keyboard, fullscreen, notifications off, and the same chair, distance and lighting every time.
3. Treat the first run as practice, because the second run usually improves.
4. Log the conditions alongside each run: sleep, caffeine, time of day, medication. The useful signal is the change against your own baseline under controlled conditions.
5. Download the JSON. It holds every trial and the head path, and you can reopen it on the page later.

## Privacy

Everything runs in the browser. Camera frames go to a face detector (MediaPipe, loaded from a CDN) running on your device and are discarded. Only head coordinates are kept, and only in memory. A short summary of each run is saved in your browser's local storage for the history table. Nothing is sent to this site or anywhere else.

## Why this exists

I took QbTest in December 2026. The [[about-me/sessions/2026-12-08-qbtest|results]] were mixed: activity Q = 1.7, above the cut-off, but inattention and impulsivity on the typical side of average. The full report gives the raw figures for quarters 2 to 4 to compare with this test: reaction time 490 ms, reaction-time variability 94 ms, omissions 0.9 %, commissions 0 %, time active 13 %, distance 7.1 m and area 25 cm². Meanwhile, the useful next step is to run this test several times under logged conditions and see whether the movement stays high from day to day. That is a single informal data point, not a validation.
