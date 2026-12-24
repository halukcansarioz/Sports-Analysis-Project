
# ⚽ Sports Analysis Study

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/halukcansarioz/spor-analizi-calismasi/blob/main/veri_madencili%C4%9Fi.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)](#)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)](#)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)](#)
[![CI](https://github.com/halukcansarioz/Sports-Analysis-Project/actions/workflows/ci.yml/badge.svg)](https://github.com/halukcansarioz/Sports-Analysis-Project/actions/workflows/ci.yml)

Welcome to the **Sports Analysis Study** repository! This project focuses on exploring, cleaning, and analyzing sports‑related datasets to uncover trends, player statistics, and match performance insights using data science methodologies.


## 📚 Table of Contents
- [About the Project](#about-the-project)
- [Features & Scope](#features--scope)
- [Tech Stack](#tech-stack)
- [Installation & Usage](#installation--usage)
- [Interactive Web Demo](#interactive-web-demo)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [Contact](#contact)
- [License](#license)

---

## About the Project

As part of my continuous self‑improvement journey after graduating from Ankara University Computer Engineering, I have been taking online courses and developing projects in Front‑end, Back‑end, and data science fields. This repository is a practical study applying data analysis and visualization techniques to the sports domain.

- **Developer:** Haluk Can SARIÖZ
- **Type:** Data Analysis / Data Mining
- **Platform:** Jupyter Notebook / Google Colab
- **Experience:** 6 months Full Stack development with Ruby on Rails

---

## Features & Scope

- **Exploratory Data Analysis (EDA):** In‑depth exploration of sports datasets to understand distributions, correlations, and key metrics.
- **Data Cleaning & Preprocessing:** Handling missing values, standardizing formats, and preparing raw sports data for analysis.
- **Data Visualization:** Creating charts, graphs, and heatmaps to visually represent player/team performance and historical trends.
- **Statistical Insights:** Extracting meaningful patterns and statistics to answer specific sports‑related analytical questions.

---

## Pipeline Architecture

```mermaid
flowchart LR
    A[NBA Raw Data] --> B[Data Preparation & Cleaning]
    B --> C[Feature Engineering]
    C --> D[Model Training & Tuning]
    D --> E1[XGBoost]
    D --> E2[LightGBM]
    D --> E3[CatBoost]
    E1 --> F[Evaluation & Predictions]
    E2 --> F
    E3 --> F
```



## Tech Stack

| Category | Technology |
|:---------|:-----------|
| **Language** | Python |
| **Data Processing** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn |
| **Environment** | Jupyter Notebook / Google Colab |
| **Version Control** | Git & GitHub |

---

## Installation & Usage

### Prerequisites
- [Python 3.x](https://www.python.org/downloads/)
- Git

### Steps

**1. Clone the repository:**
```bash
git clone https://github.com/halukcansarioz/Sports-Analysis-Project.git
```

**2. Navigate to the project directory:**
```bash
cd Sports-Analysis-Project
```

**3. Create a virtual environment (recommended):**
```bash
python -m venv venv
source venv/bin/activate   # Linux / macOS
venv\Scripts\activate      # Windows
```

**4. Install the required libraries:**
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**5. Launch the notebook:**
```bash
jupyter notebook
```
Open the `veri_madenciliği.ipynb` file in your browser.

### Using Google Colab
To run the notebook directly in your browser without any installation, click the **"Open in Colab"** badge above.

---


## Interactive Web Demo

An interactive Streamlit demo (`app.py`) is included to explore NBA player performance profiles and predict next-game fantasy points in real time.

### Features
- **Player Archetype Presets:** Switch between Guard, Wing, and Center archetypes or customize recent averages (`MIN`, `PTS`, `REB`, `AST`, `STL`, `BLK`, `TOV`, `FG%`).
- **Dual Prediction Comparison:** Compares the **NBA Standard Fantasy Scoring Formula** against a **Ridge Regression** model prediction.
- **Visual Analytics:** Displays a simulated 10-game trend with next-game projection and a per-stat fantasy point contribution breakdown.

### Run Locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

---

## Project Structure
```text
spor-analizi-calismasi/
├── veri_madenciliği.ipynb      # Main analysis notebook (Colab‑compatible)
├── README.md                    # Project documentation
└── .gitattributes               # Git configuration file
```

---

## Contributing
Contributions, bug reports, and feature requests are welcome!

1. **Fork** this repository.
2. Create a **Branch** (`git checkout -b feature/NewAnalysis`).
3. Make your changes and **Commit** (`git commit -m 'Add: New analysis'`).
4. **Push** your code (`git push origin feature/NewAnalysis`).
5. Open a **Pull Request**.

---

<a name="contact"></a>
## Author & Contact
- **Haluk Can Sarıöz** — System & Test Engineer @ TÜBİTAK BİLGEM
- **Portfolio:** `https://halukcansarioz.github.io/`
- **LinkedIn:** `https://www.linkedin.com/in/halukcan-sar%C4%B1%C3%B6z/`
- **GitHub:** `https://github.com/halukcansarioz`
- **X:** `https://x.com/OzHalukcan`
- **Email:** `halukcansarioz19@gmail.com`

---

*If you found this project helpful, don't forget to ⭐ it!*

---

## License
This project is licensed under the [MIT License](LICENSE).
