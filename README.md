[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001382-blue)](https://doi.org/10.82901/nemar.nm001382)

# WBCIC-SHU Motor Imagery Dataset

## Overview
This BIDS `raw` dataset contains the continuous 64-channel Neuracle electroencephalography (EEG) recordings (**186** recordings across **62** healthy adult participants, 3 multi-day sessions per participant; **127.83 hours** total header-measured duration; **41,613** trigger events) from the **WBCIC-SHU Motor Imagery Dataset** (derived from the 2019 World Robot Conference Contest - BCI Robot Contest Motor Imagery benchmark), described in Yang et al. (*Scientific Data*, 2025).

The cohort comprises two disjoint motor-imagery sub-cohorts kept strictly distinct via `sub-2C*` and `sub-3C*` participant labels:
- **Two-class cohort (`2C`, 51 participants, 153 recordings)**: left hand-grasping (`1`) and right hand-grasping (`2`) motor imagery across 3 sessions (`ses-01`, `ses-02`, `ses-03`). Note: upstream `participants_2C.tsv` lists 52 rows (`sub-001..sub-052`) and the archive README mentions 53, whereas `sourcedata/2C dataset/` and Table 3 / Fig. 8 of Yang et al. (2025) contain 51 two-class participants (`51 + 11 = 62` total participants).
- **Three-class cohort (`3C`, 11 participants, 33 recordings)**: left hand-grasping (`1`), right hand-grasping (`2`), and dual foot-hooking (`3`) motor imagery across 3 sessions (`ses-01`, `ses-02`, `ses-03`).

## Upstream Source Citation & Rights
- **Upstream title**: WBCIC-SHU Motor Imagery Dataset
- **Registered DataCite creators**: Banghua Yang, Fenqi Rong (companion *Scientific Data* 2025 article authors: Banghua Yang, Fenqi Rong, Yunlong Xie, Du Li, Jiayang Zhang, Fu Li, Guangming Shi, Xiaorong Gao)
- **Pinned dataset release**: DOI `10.25452/figshare.plus.22671172.v5`, Version `5` (https://doi.org/10.25452/figshare.plus.22671172.v5)
- **Companion publication**: Yang, B. et al. (2025). *A multi-day and high-quality EEG dataset for motor imagery brain-computer interface*. Scientific Data, 12, 488. https://doi.org/10.1038/s41597-025-04826-y
- **License**: Creative Commons Attribution 4.0 International (`CC-BY-4.0`, registered in Figshare+ DataCite rights and `dataset_description.json`; note that a BIDS template paragraph inside the archive `README.md` mentions `ODC-BY` right above the `https://creativecommons.org/licenses/by/4.0/` URL).

## What Is Included vs. Omitted in This BIDS Conversion
- **Converted (`raw` continuous BDF subset)**: All **186** continuous 1,000 Hz 64-channel Neuracle `data.bdf` recordings (`59` scalp EEG channels `Fpz..O2`, `4` EOG channels `HEOR`, `HEOL`, `VEOU`, `VEOL`, and `1` `ECG` channel), with non-ASCII microvolt bytes repaired to ASCII `uV` in the 8-byte BDF physical-dimension header field; all **186** paired Neuracle `evt.bdf` trigger files converted into BIDS `*_task-motorimagery_events.tsv`; participant demographics from `participants_2C.tsv` / `participants_3C.tsv`; and `derivatives/neuralreport/` QC summary.
- **Omitted**: Preprocessed epoched `.mat` files, deep-learning baseline scripts (`code/`), unscreened Neuracle `recordInformation.json` device sidecars (which contain raw operator/participant strings), and the redundant raw `evt.bdf` container files after event extraction.

## De-identification & Ethics
- All 256-byte BDF headers were scrubbed (`Local Patient Identification` = `X X X X`, `Local Recording Identification` = `Startdate 01-JAN-1985 X X X`, `startdate` = `01.01.85`), and `recordInformation.json` files were excluded prior to repository initialization.
- **Ethics approval**: The study receives approval from the Tsinghua University Medical Ethics Committee (approval number: 20190002) and adhered to the Declaration of Helsinki principles.
