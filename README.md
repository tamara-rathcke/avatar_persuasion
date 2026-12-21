# The role of speakers' accent and ethnicity and listeners' political orientation on the perception and comprehension of spoken vs. written political statements

Tamara V. Rathcke, Scott Kunkel, Alec Gallo, Massimiliano Canzi, María Alejandra Quirós-Ramírez, Stephan Streuber,
Diego Frassinelli, Susumu Shikano

This repository holds the data, analysis code and example stimuli of the paper, published online in Social
Sciences & Humanities Open in December 2026 and part of volume 15 (March 2027):
[doi:10.1016/j.ssaho.2026.104170](https://doi.org/10.1016/j.ssaho.2026.104170).

## Abstract

Background. Spoken language combines linguistic content with socio-indexical cues about the speaker, yet how
these two sources of information jointly shape the perception and comprehension of speech remains poorly
understood. This study investigated how speakers' accent and ethnicity, and listeners' political orientation
influenced agreement with political statements across reading and listening modalities in a large British English
sample.

Methods. 321 participants aged 18-79 rated their agreement with right-wing and left-wing statements during
silent reading and after hearing paraphrased versions of the same statements spoken in Standard Southern British,
German-accented, or Indian-accented English or after viewing high-fidelity virtual avatars representing Caucasian,
African, or South Asian ethnic guises paired with the three accents.

Results. Agreement ratings were lower for Indian-accented compared to British and German-accented speech,
independently of accent comprehensibility. No effect of speaker ethnicity on agreement was found. Listener
political orientation predicted agreement asymmetrically. Liberal participants agreed less with spoken than
written statements regardless of speaker background. No such shift was detected among conservative participants,
although this subgroup was relatively small.

Conclusions. These results suggest that social evaluation rather than processing fluency drives accent-based
effects and indicate that ethnicity-based priming demonstrated in previous static-image paradigms may not extend
to dynamic audio-visual speech processing. Political orientation effects highlight that individual differences in
source-cue sensitivity, previously documented for written text, extend to the auditory domain.

## Contents

| Path | Content |
|---|---|
| `analysis.Rmd` | All analyses reported in the paper |
| `analysis.html` | The rendered analysis, with all output and plots |
| `data/data_for_analysis.csv` | Agreement ratings, comprehensibility, political orientation and response times |
| `data/verbal_guise.csv` | Speaker status evaluations |
| `figures/` | The figures of the paper, written by `analysis.Rmd` |
| `stimuli/` | Example audio-visual stimuli |
| `renv.lock` | The R and package versions used |
| `.Rprofile`, `renv/` | The setup of {renv}, which installs these versions |
| `LICENSE.md` | The licence |
| `CITATION.cff` | How to cite the paper |

## Reproducing the analysis

`renv.lock` records R 4.6.2 and the package versions used to render `analysis.html`. Open the project folder in R
(or RStudio), install those versions and render the analysis:

```r
renv::restore()
rmarkdown::render("analysis.Rmd")
```

Rendering needs pandoc, which comes with RStudio. It writes `analysis.html` and the five figures in `figures/`.

## Data

### data_for_analysis.csv

One row per participant and spoken statement: 311 participants and 24 statements, 7,464 rows. Each participant
contributes 24 Δ-agreement scores.

| Column | Content |
|---|---|
| `id` | Participant |
| `response` | Agreement with the spoken statement, from 0 (strongly disagree) to 100 (strongly agree) |
| `rt` | Response time of the agreement rating, in milliseconds |
| `stimulus` | Stimulus file |
| `exp` | Modality: `AO` (audio-only) or `AV` (audio-visual) |
| `question` | Topic and version of the statement |
| `version` | Political stance of the statement: `left` or `right` |
| `ethnicity` | Ethnicity of the avatar: `White`, `Indian` or `African` (Caucasian, South Asian and African in the paper); `NA` in the audio-only modality |
| `accent` | Accent of the speaker: `British`, `German` or `Indian` |
| `speaker` | Speaker: two per accent |
| `bsl_response` | Agreement with the written statement at baseline, from 0 to 100 |
| `differential_response` | Δ-agreement: `response` minus `bsl_response` |
| `gender` | Gender of the participant: `F` or `M` |
| `age` | Age of the participant in years |
| `comp_rating` | Comprehensibility of the speaker, from 1 (not at all) to 7 (very) |
| `left_right` | Self-placement on the left-right scale; higher values are further right |
| `british_election` | Composite score of six British Election Study items; higher values are further right |

### verbal_guise.csv

One row per participant, speaker and status trait. The file includes participants later excluded by quality
control; the analysis keeps only the 311 participants in `data_for_analysis.csv`.

| Column | Content |
|---|---|
| `id` | Participant |
| `response` | Rating of the trait, from 1 (not at all) to 7 (very) |
| `stimulus` | Stimulus file |
| `exp` | Modality: `AO` (audio-only) or `AV` (audio-visual) |
| `ethnicity` | Ethnicity of the avatar: `White`, `Indian` or `African` |
| `accent` | Accent of the speaker: `British`, `German` or `Indian` |
| `speaker` | Speaker |
| `question` | Trait: `competent`, `educated`, `intelligent`, `professional` or `successful` |

## Figures

| File | Content |
|---|---|
| `political_orientation.tiff` | Distribution of political orientation scores |
| `baseline_agreement.tiff` | Agreement at baseline by statement version and political orientation |
| `comprehensibility.tiff` | Comprehensibility by modality, accent, and accent and ethnicity |
| `speaker_status.tiff` | Speaker status by avatar ethnicity |
| `delta_agreement.tiff` | Distribution of Δ-agreement, and Δ-agreement by accent and political orientation |

## Stimuli

The three example audio-visual stimuli are German-accented English with the African, Caucasian and South Asian
avatar guises.

## Licence and citation

Copyright (c) 2026 the authors. All material in this repository (data, code, figures and stimuli) is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); see `LICENSE.md`. If you use any of it, please cite the
paper:

> Rathcke, T. V., Kunkel, S., Gallo, A., Canzi, M., Quirós-Ramírez, M. A., Streuber, S., Frassinelli, D., &
> Shikano, S. (2027). The role of speakers' accent and ethnicity and listeners' political orientation on the
> perception and comprehension of spoken vs. written political statements. *Social Sciences & Humanities Open*,
> *15*, 104170. https://doi.org/10.1016/j.ssaho.2026.104170
