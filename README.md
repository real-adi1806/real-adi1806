# Adithya Krishnan

First-year medical student at Barts and The London. I test whether medical AI still gives patients the right risk once the patient mix changes.

On a public retinal benchmark, a model held its AUC of 0.89 in a differently mixed group and still predicted 39% more risk than the patients had. AUC scores ranking, so it can't show that error. My code measures the gap and corrects the part a single number can fix.

London · [a.r.krishnan@smd26.qmul.ac.uk](mailto:a.r.krishnan@smd26.qmul.ac.uk) · ORCID [0009-0009-5657-8227](https://orcid.org/0009-0009-5657-8227)

## Work

| Repo | What it shows |
|---|---|
| **[fundus-cimt-calibration-audit](https://github.com/real-adi1806/fundus-cimt-calibration-audit)** | Calibration audit of the China-Fundus-CIMT benchmark (2,903 patients, 5,806 eye photographs). Held-out AUC 0.8947, observed over expected risk 0.719 (95% CI 0.653 to 0.782). Adding image features changed none of it. Sole author; paper under peer review at *Diagnostic and Prognostic Research*. |
| **[calibration-shift](https://github.com/real-adi1806/calibration-shift)** | Python package (`calshift`). Run it on a CSV of outcomes and predicted risks: it reports calibration next to AUC and applies the one-number prevalence correction. Simulated at a 10% screening prevalence, the benchmark model above predicts 5.5 times too much risk. Needs only numpy. |
| **[ecg-age-gap-bias](https://github.com/real-adi1806/ecg-age-gap-bias)** | Replication on 233,647 patients (CODE-15%). The AI ECG age gap tracks chronological age (r = -0.38). In the crude split, older-looking hearts die less (3.02% vs 4.57%); correct for age and they die more (5.14% vs 2.57%). `verify.py` checks all 211 quoted figures against the code. |
| **[render-vs-reference](https://github.com/real-adi1806/render-vs-reference)** | Command-line tool (`pixel-truth`) that measures a rendered image against a reference and catches four ways those numbers come out wrong. Needs only Pillow. |

## Now building

A low-cost retinal camera built around a phone, so I can test whether retinal risk models stay calibrated on cheap handheld images. It's for a model eye only and hasn't taken its first picture yet. The code isn't public yet.

I want to work with researchers on clinical prediction, calibration and ECG AI. Email me at the address above.

<sub>Research code. None of it is a medical device or meant for clinical use.</sub>
