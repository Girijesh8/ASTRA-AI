<div align="center">

# 🌌 ASTRA AI

<!-- ASTRA-DEPLOYMENT-START -->

## Live Website

[![Live Demo](https://img.shields.io/badge/Live_Demo-ASTRA_AI-0ea5e9?style=for-the-badge&logo=vercel)](https://astra-ai-vercel.vercel.app)

**Explore ASTRA AI:** https://astra-ai-vercel.vercel.app

ASTRA AI is an independent machine learning and space exploration project combining asteroid classification, interactive 3D astronomy and NASA astronomical data.

### Interactive Features

- Interactive 3D Solar System.
- Planetary exploration and cinematic viewing.
- Searchable database of 43,057 asteroids.
- Illustrative asteroid-specific 3D reconstructions.
- Animated Earth close-approach visualization.
- Deep Universe exploration.
- AI-powered asteroid hazard classification.
- Logistic Regression, Decision Tree and Random Forest.
- Live NASA/JPL close-approach tracking.
- Model performance and explainable AI dashboards.
- Responsive desktop and mobile interfaces.
- Dedicated mobile scrolling and 3D interaction modes.

### Production Architecture

```mermaid
flowchart TD
    A[User Browser] --> B[Vercel Frontend]
    B --> C[Three.js Visualizations]
    B --> D[ONNX Runtime Web]
    B --> E[Plotly Analytics]
    B --> F[Vercel Serverless API]
    D --> G[Trained ML Models]
    D --> H[Asteroid Dataset]
    F --> I[NASA JPL API]
```

### Technology Stack

| Component | Technology |
|---|---|
| Machine Learning | Python, Scikit-learn |
| Data Processing | Pandas, NumPy |
| Browser Inference | ONNX Runtime Web |
| 3D Visualizations | Three.js |
| Analytics | Plotly |
| Frontend | HTML, CSS, JavaScript |
| Live Data | NASA/JPL APIs |
| Deployment | Vercel |
| Version Control | GitHub |

### Production Improvements

- Browser-based machine learning inference.
- Responsive mobile layouts.
- Corrected planetary camera proportions.
- Improved asteroid viewing distance.
- On-demand visualization loading.
- Cached original-resolution graphical assets.
- Serverless astronomical data integration.

### Scientific Disclaimer

ASTRA AI is an independent educational and research project, not an official NASA product.

Machine learning classifications are experimental and should not be used for operational planetary defense decisions. Asteroid reconstructions and orbital visualizations are illustrative.

<!-- ASTRA-DEPLOYMENT-END -->


### AI-Powered Asteroid Hazard Classification & Space Exploration

*Exploring Space. Understanding Data. Building Intelligence.*

![Python](https://img.shields.io/badge/Python-3.13-blue?style=for-the-badge&logo=python)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-orange?style=for-the-badge)
![NASA](https://img.shields.io/badge/NASA-Data-darkblue?style=for-the-badge)
![Gradio](https://img.shields.io/badge/Gradio-Dashboard-orange?style=for-the-badge)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-ML-yellow?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-Deployment-blue?style=for-the-badge)

</div>

---

## 🚀 Project Overview

ASTRA AI is an independent AI-powered platform for near-Earth
asteroid hazard classification and interactive space exploration.

The project integrates NASA asteroid data, machine learning,
data science, astronomical visualizations and a cinematic
web application into a unified research and educational platform.

## 📊 Dataset Overview

| Parameter | Value |
|---|---:|
| Unique Asteroids | 43,057 |
| Potentially Hazardous Asteroids | 2,554 |
| Non-Hazardous Asteroids | 40,503 |
| Hazardous Class | 5.93% |
| Non-Hazardous Class | 94.07% |
| Models Evaluated | 4 |

## ✨ Key Features

### 🪐 Cinematic Solar System
- Immersive solar system experience
- Realistic planetary textures
- Interactive astronomical visualizations

### ☄️ Asteroid Explorer
- Individual asteroid search
- Orbital and physical characteristics
- Interactive asteroid visualization
- Exploration of Apophis, Bennu and Eros

### 🤖 AI Hazard Classification
- Machine learning-based classification
- Four selectable classification approaches
- Interactive prediction interface
- Model performance comparison

### 🌍 Earth Flyby
- Near-Earth asteroid visualization
- Close-approach exploration
- Live NASA asteroid information

### 🌌 Deep Universe
- Immersive deep-space exploration
- Interactive astronomical visualizations

### 📈 Analytics Dashboard
- Classification metrics
- Feature importance analysis
- Model comparison charts
- Exploratory data analysis

---

## 🧠 Machine Learning Performance

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Baseline | 94.07% | 0.00% | 0.00% | 0.0000 | 0.5000 |
| Logistic Regression | 73.42% | 13.45% | 63.99% | 0.2222 | 0.7723 |
| Decision Tree | 72.42% | 13.10% | 64.77% | 0.2180 | 0.7182 |
| Random Forest | 91.65% | 24.63% | 19.77% | 0.2193 | 0.8124 |

### Key Findings

- Random Forest achieved the highest ROC-AUC of 0.8124.
- Decision Tree achieved the highest hazardous-class recall.
- Logistic Regression achieved the highest F1 score.
- The baseline classifier failed to identify hazardous asteroids
  despite achieving high overall accuracy.
- Accuracy alone is insufficient for imbalanced datasets.

---


## 📊 Visual Analytics

### Dataset Distribution

![Dataset Distribution](assets/dataset_distribution.png)

### Machine Learning Performance

![Model Comparison](assets/model_comparison.png)

### ROC-AUC Comparison

![ROC-AUC Comparison](assets/roc_auc_comparison.png)

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[NASA Asteroid Data] --> B[Data Preprocessing]
    B --> C[Exploratory Data Analysis]
    C --> D[Machine Learning Training]
    D --> E[Model Evaluation]
    E --> F[Hazard Classification]
    F --> G[Gradio Application]
    H[Live NASA Data] --> G
    I[Space Visualizations] --> G
    G --> J[ASTRA AI Dashboard]
```

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Visualization | Plotly, Matplotlib |
| Web Application | Gradio |
| Frontend | HTML, CSS, JavaScript |
| Data Sources | NASA Asteroid Data and APIs |
| Serialization | Joblib, Cloudpickle |
| Development | Google Colab |
| Containerization | Docker |
| Version Control | Git and GitHub |

---

## 📁 Repository Structure

| File | Purpose |
|---|---|
| app.py | Main web application |
| requirements.txt | Python dependencies |
| Dockerfile | Container configuration |
| asteroid_dataset.csv | Asteroid dataset |
| all_trained_models.joblib | Trained models |
| model_features.joblib | Model features |
| model_performance.csv | Evaluation results |
| feature_importance.csv | Feature analysis |
| solar_system.html | Solar system visualization |
| asteroid_explorer.html | Asteroid exploration |
| earth_flyby.html | Earth flyby visualization |
| deep_universe.html | Deep-space exploration |

Additional application resources are retained alongside
the main application to preserve functionality.

---

## ⚙️ Installation (planned full release)

Python 3.13 is recommended for compatibility.

```bash
git clone https://github.com/Girijesh8/ASTRA-AI.git
cd ASTRA-AI
pip install -r requirements.txt
python app.py
```

Open the local application address displayed in the terminal.

Independent installation verification is pending.
Only load serialized models and resources from trusted sources.

---

## 🎯 Project Objectives

- Apply machine learning to astronomical data.
- Explore potentially hazardous asteroid classification.
- Investigate imbalanced classification problems.
- Compare supervised machine learning algorithms.
- Develop an interactive end-to-end AI application.
- Make astronomical data accessible through visualization.

---

## 🔮 Future Enhancements

- Improved hazardous-class recall
- Hyperparameter optimization
- Explainable AI integration
- Advanced class imbalance handling
- Expanded astronomical datasets
- Permanent public cloud deployment
- Further scientific validation

---

## 🙏 Acknowledgements

- NASA and NASA Jet Propulsion Laboratory
- Scikit-learn
- Gradio
- Plotly
- Google Colab
- Open-source scientific Python community

Third-party datasets and visual assets remain subject to
their respective usage and attribution requirements.

---

## ⚠️ Scientific Disclaimer

ASTRA AI is intended for educational and research purposes.

Its machine learning classifications are not official
asteroid impact predictions or planetary defense assessments.

This project is independent and is not affiliated with,
endorsed by, or operated by NASA.

---

## 👨‍💻 Developer

**Girijesh8**

[GitHub Profile](https://github.com/Girijesh8)

---

<div align="center">

### ⭐ Star this repository if you find the project interesting!

**ASTRA AI — Exploring the Universe through Artificial Intelligence**

</div>

## Sources and Attribution

See [Sources and Attribution](ATTRIBUTION.md) for data sources, imagery credits and licensing information.


## Release Status

Project documentation, evaluation results and dependency configuration are available. The complete executable application and visual assets are pending release review.