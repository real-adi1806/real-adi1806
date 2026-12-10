# Adithya Krishnan

First-year medical student at Barts and The London. I test whether medical AI still gives patients the right risk once the patient mix changes.

On a public retinal benchmark, a model held its AUC of 0.89 in a differently mixed group and still predicted 39% more risk than the patients had. AUC scores ranking, so it can't show that error. My code measures the gap and corrects the part a single number can fix.

London · [a.r.krishnan@smd26.qmul.ac.uk](mailto:a.r.krishnan@smd26.qmul.ac.uk) · ORCID [0009-0009-5657-8227](https://orcid.org/0009-0009-5657-8227)

## Work

| Repo | What it shows |
|---|---|
| **[fundus-cimt-calibration-audit](https://github.com/real-adi1806/fundus-cimt-calibration-audit)** | Calibration audit of the China-Fundus-CIMT benchmark (2,903 patients, 5,806 eye photographs). Held-out AUC 0.8947, observed over expected risk 0.719 (95% CI 0.653 to 0.782). Adding image features changed none of it. Sole author. |
| **[calibration-shift](https://github.com/real-adi1806/calibration-shift)** | Python package (`calshift`). Run it on a CSV of outcomes and predicted risks: it reports calibration next to AUC and applies the one-number prevalence correction. Simulated at a 10% screening prevalence, the benchmark model above predicts 5.5 times too much risk. Needs only numpy. |
| **[ecg-age-gap-bias](https://github.com/real-adi1806/ecg-age-gap-bias)** | Replication on 233,647 patients (CODE-15%). The AI ECG age gap tracks chronological age (r = -0.38). In the crude split, older-looking hearts die less (3.02% vs 4.57%); correct for age and they die more (5.14% vs 2.57%). `verify.py` checks all 211 quoted figures against the code. Paper under review at *Physiological Measurement*. |
| **[retfound-cheap-camera-audit](https://github.com/real-adi1806/retfound-cheap-camera-audit)** | Frozen RETFound plus age and sex on 2,903 patients, scored at five simulated cheap-camera tiers. AUC barely moves (0.855 to 0.851 at the severe tier) while mean predicted risk climbs from 70.7% to 79.5% against 70.8% observed. Refitting the intercept on about 50 local patients brings a typical clinic back inside every pre-set limit. |
| **[ecg2age-ptbxl](https://github.com/real-adi1806/ecg2age-ptbxl)** | The Broad Institute's open ECG2Age network run unchanged on 18,495 German patients (PTB-XL), with Lima et al.'s network on the same patients. ECG2Age ranks age slightly better (r 0.802 against 0.775) but reads these patients as 8.63 years older on average. Open questions to its authors: [ml4h#638](https://github.com/broadinstitute/ml4h/issues/638). |
| **[render-vs-reference](https://github.com/real-adi1806/render-vs-reference)** | Command-line tool (`pixel-truth`) that measures a rendered image against a reference and catches four ways those numbers come out wrong. Needs only Pillow. |

## Experience

- **Student Researcher, William Harvey Research Institute** (Dec 2026 to present): cardiovascular AI research project in Dr Nay Aung's group, my Year 1 Student Selected Component, research block from January 2027.
- **Student Researcher, Barts and The London** (Oct 2026 to present): self-directed research alongside my MBBS, the work above. Sole author on two manuscripts, one under review at *Physiological Measurement*.

## Tools

| Repo | What it does |
|---|---|
| **[sure-or-loud](https://github.com/real-adi1806/sure-or-loud)** | Asks a model how sure it is of each answer and checks whether "90% sure" means right 90% of the time. On 300 medical exam questions, Claude Haiku, Sonnet and Opus were all right more often than they said. |
| **[rulejury](https://github.com/real-adi1806/rulejury)** | A controlled test of whether an agent gets better by writing rules from its own mistakes. For Qwen3 4B the answer was no (55.3% with no memory, 56.1% with tested rules, every interval includes zero), and the harness reruns it on your own model. |
| **[hear-audio](https://github.com/real-adi1806/hear-audio)** | A Claude Code skill that turns the sound of a video or audio file into words with timings, loudness every 100 ms and sound events that Claude can read. |
| **[run-checkpoint](https://github.com/real-adi1806/run-checkpoint)** | Resumes a long multi-step job after a crash, skipping only the steps whose outputs still pass format checks. Standard library only. |
| **[blocky-lipsync](https://github.com/real-adi1806/blocky-lipsync)** | Turns a speech recording into a mouth-shape timeline and renders a cube-headed talking animation. |

## Now building

A low-cost retinal camera built around a phone, so I can test whether retinal risk models stay calibrated on cheap handheld images. It has photographed the retina of a model eye so far, with no human testing yet. Print files, wiring and the phone app: [retina-rig](https://github.com/real-adi1806/retina-rig).

Open to collaborating on clinical prediction, calibration and ECG AI.

<sub>Research code. None of it is a medical device or meant for clinical use.</sub>
