# AI & Data Science Competition Portfolio

![Header Image](./img/header.jpg)

Competition work by **Kodjo Josué AYITEY (Yehoshua)**, Data Scientist at Togo AI Lab: speech recognition for African languages, computer vision, Earth observation and tabular ML. This page gathers the evidence behind the results on my CV: code, certificates, rankings and press. Each featured entry is a self-contained repository with its write-up and reproduction steps.

<p align="center">
  <a href="https://zindi.world/users/yehoshua">
    <img src="./img/medal_gold.svg" width="110" alt="Zindi gold medals">
  </a>
  <a href="https://zindi.world/users/yehoshua">
    <img src="./img/medal_silver.svg" width="110" alt="Zindi silver medals">
  </a>
  <a href="https://zindi.world/users/yehoshua">
    <img src="./img/medal_bronze.svg" width="110" alt="Zindi bronze medals">
  </a>
  <br>
  <b>Zindi medals</b>
</p>

## At a glance

| | |
| :--- | :--- |
| **[Zindi](https://zindi.world/users/yehoshua)** | **[#1 in Togo](https://zindi.world/community?leaderboard=all-time&country=TG)** (all-time) · #46 worldwide, best #38 · 47 challenges · 1.2K submissions |
| **[Kaggle](https://www.kaggle.com/aaaml007)** | 46 competitions (41 solo) |
| **[Hugging Face](https://huggingface.co/yehoshua01)** | [12 ASR models](https://huggingface.co/yehoshua01) (MMS-1B, Whisper, HuBERT) for Lingala and Shona |

_Figures as of December 2026._

## 🏆 Featured Competitions

| Competition | Domain | Platform | Core tech | Result |
| :--- | :--- | :--- | :--- | :--- |
| **[Google WAXAL ASR, phase 2](./zindi/waxal-asr-phase2)** | Speech | Zindi | MMS-1B adapters, Whisper, LID routing, pseudo-labels, KenLM | **4th** · private 0.7718 (WER 0.365, CER 0.110) |
| **[3LC Multi-Vehicle Detection](./kaggle/3lc-mvdc)** | CV | Kaggle | Data-centric AI, YOLOv8n, sequence-aware split, HDBSCAN weighting | 🥈 **2nd / 97 teams** (final, offline-validated) · private mAP@0.5 0.920 · [demo](https://mvdc-heoshua.streamlit.app) |
| **[3LC Cotton Weed Detection](./kaggle/the-3lc-cotton-weed-detection-challenge)** | CV | Kaggle | Data-centric AI, YOLOv8n, 3LC label iteration | 🥉 **3rd / 203 teams** |
| **[Togo Fiber Optics Uptake](./zindi/togo-fiber-optics-uptake-prediction-challenge)** | Tabular | Zindi | MOSAIKS satellite features, stacking (XGBoost, LightGBM, CatBoost) | 🥉 **3rd / 93** · private ROC-AUC 0.927 |

Other podiums without a public repository:

- **[Lost in Transcription, Spanish–Nahuatl](https://competitions.mozilladatacollective.com/competitions/3/lost-in-transcription-sp-nh/)** (Mozilla Data Collective, 2026): **2nd / 467** on the leaderboard, private WER 0.316 with team *Team for Team*; [honorable mention](https://drivendata.co/blog/lost-in-transcription-winners) in the DrivenData winners write-up. Omnilingual ASR CTC-7B and LLM-7B (LoRA) with a per-clip selector and character language models per Nahuatl variety.
- **[MPEG-G Microbiome Classification](https://zindi.africa/zc/2XHMWwW)** (Zindi, 2025): **2nd / 73**.

## 🤖 Projects

- **[Yehoshua Oxygen](https://yehoshua-oxygen.vercel.app/)** (2026): AI agent that enters or assists with Kaggle competitions. In autonomous mode it reached 17/18 on [Kaggle First Competition](https://www.kaggle.com/competitions/first-competition-exhibition), with real-time resource monitoring and Gemini/Grok support.
- **[WAXAL ASR models](https://huggingface.co/yehoshua01)** (2026): 12 speech recognition checkpoints for Lingala and Shona (MMS-1B, Whisper-turbo, HuBERT, QLoRA Whisper large-v3), released with the WAXAL phase 2 entry.

## 📜 Certificates

<table align="center">
  <tr>
    <td align="center" width="50%">
      <a href="./certificates/3LC%20Multi-Vehicle%20Detection%20ChallengeCertificate_Second%20Place.png">
        <img src="./certificates/3LC Multi-Vehicle Detection ChallengeCertificate_Second Place.png" width="360" alt="3LC Multi-Vehicle Detection certificate">
      </a>
      <br><br>
      <b>🥈 2nd Place: 3LC Multi-Vehicle Detection</b>
      <br>
      <sub>🚗 Kaggle · 3LC.AI · June 2026</sub>
    </td>
    <td align="center" width="50%">
      <a href="./certificates/Jack517-Togo%20Fiber%20Optics%20Uptake%20Prediction%20Challenge.png">
        <img src="./certificates/Jack517-Togo Fiber Optics Uptake Prediction Challenge.png" width="360" alt="Togo Fiber Optics certificate">
      </a>
      <br><br>
      <b>🥉 3rd Place: Togo Fiber Optics Uptake Prediction</b>
      <br>
      <sub>🇹🇬 Zindi · Ministry of Digital Economy (Togo) · June 2024</sub>
    </td>
  </tr>
</table>

<p align="center">
  <a href="./certificates/"><b>🗂️ Browse all 12 certificates</b></a>
</p>

## 🛠️ Repository structure

This root repository holds no code. Each competition is its own Git repository, pulled in as a submodule under `zindi/` or `kaggle/`:

```text
zindi/
├── togo-fiber-optics-uptake-prediction-challenge
└── waxal-asr-phase2
kaggle/
├── 3lc-mvdc
└── the-3lc-cotton-weed-detection-challenge
```

Inside each one, the layout is the same where it applies:

```text
<competition>/
├── data/           # Datasets (sampled or links)
├── notebooks/      # Exploration and modelling
├── src/            # Reusable source code
├── scripts/        # Automation and data processing
├── submissions/    # Final predictions and submission logs
└── README.md       # Write-up and reproduction steps
```

## ⚙️ Setup

```bash
git clone --recurse-submodules https://github.com/yehoshua0/competitions-portfolio.git
cd competitions-portfolio
```

Already cloned without submodules: `git submodule update --init --recursive`. Dependencies are listed in each competition's own `README.md` or `requirements.txt`.

## 📢 They talked about it

- [Meet the winners of the Lost in Transcription Challenge](https://drivendata.co/blog/lost-in-transcription-winners), DrivenData blog, honorable mention for the Spanish–Nahuatl track · December 9, 2026
- [We Have Our Winners! The 3LC.AI Multi-Vehicle Detection Challenge Has Concluded!](https://www.linkedin.com/posts/rishikesh-avinash-jadhav_machinelearning-computervision-objectdetection-activity-7476312948538478592-z6lw), LinkedIn post, 2nd place: "a repeat top performer across our challenges" · 2026
- [We Have Our Winners! The 3LC.AI Cotton Weed Detection Challenge Has Concluded!](https://www.linkedin.com/posts/rishikesh-avinash-jadhav_machinelearning-computervision-objectdetection-activity-7404907853053894656-rG2h), LinkedIn post · December 10, 2025
- [Awards ceremony: "AI Challenge: Predicting the adoption of fiber optics in Togo"](https://digital.gouv.tg/evenements/ceremonie-de-remise-de-prix-challenge-ia?lang=en), Ministry of Digital Economy and Digital Transformation (MENTD), with the Togo Digital Agency (ATD) and Zindi · October 18, 2024

## 📫 Connect

- **GitHub:** [yehoshua0](https://github.com/yehoshua0)
- **Zindi:** [yehoshua](https://zindi.world/users/yehoshua)
- **Kaggle:** [aaaml007](https://www.kaggle.com/aaaml007)
- **Hugging Face:** [yehoshua01](https://huggingface.co/yehoshua01)
- **LinkedIn:** [yehoshua1](https://www.linkedin.com/in/yehoshua1/)
- **Website:** [yehoshua.heoshua.com](https://yehoshua.heoshua.com/)

---

_Last updated: 2026-12-17_
