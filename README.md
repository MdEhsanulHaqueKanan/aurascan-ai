<div align="center">
  <h1>AuraScanAI - AI Model Research & Training</h1>
</div>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white"/>
  <img alt="Pandas" src="https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img alt="NumPy" src="https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white"/>
  <img alt="Kaggle" src="https://img.shields.io/badge/Kaggle-035a7d?style=for-the-badge&logo=kaggle&logoColor=white"/>
</p>

This repository is the central R&D hub for the **AuraScanAI** project. It contains the complete end-to-end pipeline for data exploration, data processing, model architecture definition, and the final model training. This is the "engine room" where the `best_model.pth` artifact, which powers the final application, was created.

---

## 🚀 Live Demo & Showcase

The research and model developed in this repository power a fully deployed, full-stack web application.

**Live Application:** **[aurascan-ai.vercel.app](https://aurascan-ai.vercel.app/)**

### Live Demo in Action
![AuraScanAI Live Demo](./assets/AuraScanAI_demo.gif)
<p align="center"><em>Live demo of the full analysis workflow: from image upload to the final, data-driven damage report.</em></p>

### Final Application Screenshot
![AuraScanAI Screenshot](./assets/AuraScanAI_screenshot.png)

---

## 🌐 Full Project Ecosystem

This research repository is the foundation for the deployed, full-stack application.

*   **Live Backend API:** **[Hugging Face Spaces](https://huggingface.co/spaces/ehsanulhaque92/AuraScanAI)**
*   **Backend Source Code:** **[MdEhsanulHaqueKanan/aurascan-api](https://github.com/MdEhsanulHaqueKanan/aurascan-api)**
*   **Frontend Source Code:** **[MdEhsanulHaqueKanan/aurascan-frontend](https://github.com/MdEhsanulHaqueKanan/aurascan-frontend)**

---

## 🔬 Project Workflow & Methodology

This project followed a rigorous, multi-stage MLOps workflow:

**1. Data Sourcing & Exploratory Data Analysis (EDA):**
*   The project began with a thorough EDA process documented in `notebooks/01_data_exploration.ipynb`.
*   Data was aggregated from two high-quality Kaggle sources: the **Car Damage Severity Dataset** and the **VehiDE Dataset**.

**2. Automated Data Processing Pipeline:**
*   The script `src/data/make_dataset.py` serves as a reproducible data engineering pipeline, processing over **15,500 raw images** into a single, clean `annotations.csv` file for model training.

**3. Model Architecture:**
*   The model, defined in `src/models/model.py`, is a multi-task **Vision Transformer (`vit_base_patch16_224`)** with custom prediction heads for severity classification and bounding box regression.

**4. Model Training:**
*   The model was trained for **10 epochs** in the cloud on a **Kaggle NVIDIA T4 GPU**.
*   It achieved a best **validation loss of 248.27** at epoch 6, and the best model weights were saved for deployment.
*   The complete training process is documented in `notebooks/02_model_training_kaggle.ipynb`.

---

## 📂 Repository Structure

*   `assets/`: Contains the GIF and screenshot for the README.
*   `configs/`: Contains the central `config.yaml` for managing all project parameters.
*   `data/`: (Gitignored) The parent directory for raw and processed datasets.
*   `models/`: Contains the final, trained `best_model.pth` artifact.
*   `notebooks/`: Contains Jupyter notebooks for exploration (`01_...`) and the final Kaggle training session (`02_...`).
*   `src/`: Contains all Python source code, organized by function.

---

## 🚀 How to Replicate

**Prerequisites:** [Anaconda](https://www.anaconda.com/products/distribution) or [Miniconda](https://docs.conda.io/en/latest/miniconda.html).

**1. Clone the Repository:**
```bash
git clone https://github.com/MdEhsanulHaqueKanan/aurascan-ai-research.git
cd aurascan-ai-research
```

**2. Create and Activate the Conda Environment:**
```bash
conda create -n aurascan python=3.10 -y
conda activate aurascan
```

**3. Install Dependencies:**
```bash
pip install -r requirements.txt
```

**4. Download Raw Data:**
*   Download the required datasets from Kaggle and place them in the `data/raw/`.

**5. Run the Pipeline:**
*   **Process Data:** `python src/data/make_dataset.py`
*   **Start Training:** `python src/training/train.py` (Requires a CUDA-enabled GPU for efficient training).