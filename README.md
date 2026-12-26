# Ethylene Modeling

By Connor Cui, high-school researcher in Dr. Zhaohui (Julene) Tong's computational biology lab at Georgia Tech since
2025. Sole author of all four abstracts below.

## Highlights

- **Two acceptances at an international ISHS symposium.** Model-IT 2027 (Stellenbosch, South Africa) accepted the
  hybrid neural-network work as an **oral talk** and the tomato threshold work as a **poster**.
- **A 100,000-fold speed-up.** A neural network built inside a published ripening model estimates a batch of avocados
  in about 8 milliseconds. Exact Bayesian fitting takes 14 to 17 minutes. On real batches, 27 of its 32 estimates closely
  matched the slow method.
- **One model, two species.** The avocado model was carried over to tomato by changing only fruit-specific inputs, then
  fitted to 13 published ethylene series from 6 laboratories and tested on laboratories it never saw.
- **A hidden threshold in the biology.** Above an activation energy of about 62 kJ mol⁻¹, tomatoes stored at 15 °C
  never start ripening, so the classic cold-storage experiment reveals almost nothing. A warmer or riper design cuts
  the uncertainty by 61%.
- **Funded and lab-based.** A month of on-site work in Atlanta in 2026, findings presented to the lab, and a $1,200
  Bowman-Brockman grant for ethylene sensors.

## The question

Avocados and tomatoes are climacteric fruit: once ripening starts, the fruit makes ethylene, and that ethylene speeds
up its own production and the softening and colour change that follow. This project takes a published mechanistic
model of that loop, built for 'Hass' avocado by Gwanpua, Qian and East (2018), and asks three questions:

1. Can the model forecast ripening at temperatures and in studies it was never fitted to?
2. Can machine learning placed inside the model make it fast enough to use batch by batch?
3. Does the same model transfer to tomato, a different species, by changing only the fruit-specific inputs?

This repository is the home page. Each folder below links to the code, data and results for one part of the project,
pinned to its latest commit.

## The parts of the project

| Folder | What it holds | Source |
|---|---|---|
| [`georgia-tech-original/`](georgia-tech-original) | The first version from the Georgia Tech visit: the avocado model notebook (`Model_Final.ipynb`) and the image pipeline that measures fruit colour from photographs (`Image_Detection_Final.ipynb`) | [Ethylene_Model](https://github.com/connor-cui/Ethylene_Model) |
| [`hass-avocado/`](hass-avocado) | The 'Hass' avocado work: temperature transfer tests on blind holdout studies, the cold-chain threshold analysis, and the hybrid neural network inside the Gwanpua model. Start at `reports/SUMMARY.md` | [`main`](https://github.com/connor-cui/hass-avocado-ml-research/tree/main) |
| [`tomato-ailsa-craig/`](tomato-ailsa-craig) | The tomato transfer for 'Ailsa Craig', fitted to digitised literature curves and tested on laboratories held out from fitting. Also holds the original cherry-tomato model and image detection. Start at `docs/ailsa_craig_STATUS.md` | [`ailsa-craig-tomato`](https://github.com/connor-cui/hass-avocado-ml-research/tree/ailsa-craig-tomato) |
| [`tomato-momotaro/`](tomato-momotaro) | 'Momotaro' tomato: how much published ethylene curves can reveal about the activation energy (the model's temperature sensitivity), and which experiments would reveal more. Start at `cultivar_models/momotaro/docs/momotaro_STATUS.md` | [`claude/momotaro-054e9b`](https://github.com/connor-cui/hass-avocado-ml-research/tree/claude/momotaro-054e9b) |
| [`tomato-micro-tom/`](tomato-micro-tom) | 'Micro-Tom' tomato, the dwarf research cultivar: the same pipeline with the protocol frozen before any test data were digitised. Start at `cultivar_models/micro-tom/docs/micro-tom_STATUS.md` | [`claude/micro-tom-f6191f`](https://github.com/connor-cui/hass-avocado-ml-research/tree/claude/micro-tom-f6191f) |

Two smaller branches are not linked as folders. [`ailsa-craig-fixes-20261206`](https://github.com/connor-cui/hass-avocado-ml-research/tree/ailsa-craig-fixes-20261206)
is already merged into the Ailsa Craig branch, and [`hass-ethylene-peak`](https://github.com/connor-cui/hass-avocado-ml-research/tree/hass-ethylene-peak)
holds only a scoping note.

## How it started: Georgia Tech

Connor has worked in Dr. Zhaohui (Julene) Tong's computational biology lab at Georgia Tech since 2025, combining
machine learning with mechanistic ripening models. In 2026 Connor spent a month on site in Atlanta collecting data
with Abigael (Abi) Wahlen, a PhD candidate, and presented the findings to the lab. The first version transferred the
avocado model to cherry tomato, using one published ethylene curve and fruit colour measured from photographs with
the image pipeline. In July 2026 Connor sent the lab a project report ("Ethylene Paper") and the data spreadsheet
("Ethylene Data"). A $1,200 Bowman-Brockman grant is funding ethylene sensors so the models can be validated on
first-hand measurements.

Since September 2026 Connor and Abi have met online every few weeks. Abi supplied the papers on data augmentation
and enzyme kinetics that shaped the synthetic-data work, and suggested 'Ailsa Craig' as the first tomato cultivar
because it is so well documented in the literature.

## What has been found so far

These are short versions. Each folder's status file has the full numbers, the tests that failed and the
limitations.

### 'Hass' avocado

- **Temperature transfer.** The model's temperature factor, frozen before testing, beat temperature-blind forecasts on
  3 of 4 external 'Hass' data sets between about 9 and 25 °C. It tied simple Q10 and fitted Arrhenius rules, and it
  failed on one season (Hopkirk 1994, 1992 harvest) with an unusually flat temperature response.
- **Cold-chain threshold.** Analysis of the model's ethylene feedback loop found a temperature threshold near 4 °C,
  which marks where the model can and cannot be trusted in cold storage.
- **Hybrid machine learning.** A neural network trained on simulations of the model returns a batch's ethylene
  parameters in about 8 ms, against 14 to 17 minutes for exact Bayesian fitting (MCMC). It was calibrated on held-out
  simulations, and on real batches 27 of 32 of its estimates closely matched the slow method. It did not transfer
  to an independent study (Eaks 1983), and that result is reported rather than dropped.

### Tomato

- **'Ailsa Craig'.** The avocado model was transferred to tomato and fitted to 13 digitised literature series from
  6 laboratories, then tested on laboratories it never saw.
- **'Momotaro'.** In simulations, tomatoes stored at 15 °C stopped ripening once the activation energy passed about
  62 kJ mol⁻¹, just above the avocado value of 59. Past that threshold the experiment reveals almost nothing about
  temperature sensitivity, and colder storage does not help. Raising the coldest temperature to 17.5 °C or picking
  riper fruit cut the uncertainty by 61%. The best estimate from eight real curves, 20 kJ mol⁻¹, rests mainly on one
  batch and failed its simulated recovery test, so it is not trusted on its own.
- **'Micro-Tom'.** The protocol and test set are frozen and digitisation is complete. Development testing is under
  way, and the primary model package does not pass on development data so far.

## Conferences and outputs

**Model-IT 2027**: the ISHS VIII International Symposium on Applications of Modelling as an Innovative Technology in the
Horticultural Supply Chain, Stellenbosch, South Africa, 27 to 30 September 2027. ISHS received all four abstracts on
15 December 2026.

| # | Title | Part | Status |
|---|---|---|---|
| 1 | Discovery of a hidden thermal tipping point in autocatalytic ethylene feedback within a mechanistic avocado ripening model | Hass | In revision (revised abstract due 15 March 2027) |
| 2 | Breaking the species barrier in ethylene modelling through mechanistic transfer learning of autocatalytic ripening dynamics from avocado to tomato | Ailsa Craig | In revision (revised abstract due 15 March 2027) |
| 3 | A hidden climacteric threshold governs activation energy identifiability and redefines optimal experimental design in a mechanistic tomato ripening model | Momotaro | **Accepted as a poster** (18 December 2026) |
| 4 | A novel hybrid neural-mechanistic framework enabling 100,000-fold faster Bayesian inference in avocado ripening models | Hass | **Accepted as an oral talk** (20 December 2026) |

Accepted presenters must register by 30 March 2027 and present in person. The full paper for the *Acta Horticulturae*
proceedings is due 31 July 2027. It is required for the oral talk (abstract 4), since ISHS may refuse the floor to an
oral presenter without one, and optional but encouraged for the poster (abstract 3).

**Exeter Biology Symposium 2027.** The research plan, handed in on 18 December 2026, asks when during the climacteric
ethylene carries the most information about avocado ripening, and whether the fast neural network can design a
shorter sampling schedule that estimates a batch's parameters as precisely as the full published one. The symposium
is on 25 April 2027.

## How the work is checked

- Test data are locked away before any fitting. Protocols and scoring code are hash-locked first, and the
  Micro-Tom test files sit in a sealed folder that the development code never reads.
- Models are tested on laboratories, harvests or studies held out from fitting, against the hardest simple baseline
  that could be found.
- Every change of plan goes in a deviations log before it runs, and failed tests stay in the record.
- Much of the code and writing was produced with AI assistance (Claude). Each part keeps a log of what the AI did.

## Main sources

- Gwanpua SG, Qian Z, East AR. Modelling ethylene regulated changes in 'Hass' avocado quality. *Postharvest Biology
  and Technology*. 2018;136:12-22. doi:10.1016/j.postharvbio.2017.10.002. The model this project builds on.
- The tomato and avocado data come from published studies, digitised from their figures and tables. Each part lists
  its sources and keeps a digitisation log.

## Getting everything on one computer

```powershell
git clone --recurse-submodules https://github.com/connor-cui/ethylene-modeling.git
```

That downloads all five parts, about 2 GB in total. To update every folder to the newest commit of its branch
later, run `git submodule update --remote` and commit the result.

Copyrighted paper PDFs, downloaded web pages and the sealed test data are kept off GitHub.
