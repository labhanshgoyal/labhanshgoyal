<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=378ADD&width=600&lines=ML+Engineer+%7C+Data+Scientist;Computer+Vision+%7C+NLP+%7C+Edge+AI;ML+Research+Intern+%40+MANIT+Bhopal;IIT+Ropar+AI+Certified;Currently+Sharpening+DSA+Fundamentals;Open+to+Internships+%26+Related+Roles" alt="Typing SVG" />
</a>

# Hi, I'm Labhansh Goyal

**ML Engineer & Data Scientist** — I build end-to-end intelligent systems: from raw data and model training to deployed APIs and interactive interfaces. My focus is applied ML, computer vision, NLP, and deep learning.

Final-year Electrical Engineering student at MITS Gwalior (2023–2027) with a Major Certification in Artificial Intelligence from IIT Ropar (coursework: Neural Networks & LLMs, Computer Vision, NLP, Data Science, Prompt Programming). Completed an ML Research Internship at MANIT Bhopal, building real-time gesture-controlled interfaces for ISRO spacecraft environments, and co-authored a manuscript on the work that is under peer review at Elsevier's *Journal of Space Safety Engineering*. Open to internships and junior roles in Data Science, ML Engineering, or AI product teams — remote and hybrid welcome.

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![HuggingFace](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

Also working with: `LightGBM` · `XGBoost` · `FAISS` · `DuckDB` · `spaCy` · `Transformers (RoBERTa)` · `MediaPipe` · `Reinforcement Learning (PPO)` · `Mixed Precision (AMP)` · `pytest` · `ruff` · `Prophet`

---

## Currently Learning

**Data Structures & Algorithms** — Sharpening core CS fundamentals in Java for technical interviews and to write more efficient, production-grade ML systems.
`Java` · `Arrays & Strings` · `Trees & Graphs` · `Dynamic Programming` · `Problem Solving`

---

## Experience

**ML Research Intern — Real-Time Contactless HCI for Space Missions (ISRO)**
*Maulana Azad National Institute of Technology (MANIT), Bhopal* · June 2026 – July 2026

- Developed a real-time contactless gesture recognition system for ISRO spacecraft, achieving 91.7% accuracy and a 0.89 macro F1-score across 11 gesture classes using a hybrid CNN-GRU architecture.
- Engineered a two-stage MediaPipe pipeline for 3D skeletal tracking, reducing input dimensionality by 14,000× and enabling 30 FPS execution on CPU-only edge hardware.
- Built an adversarial testing framework across 5 space-specific conditions, sustaining 88% accuracy under sensor noise and 78% accuracy with glove occlusion.

---

## Projects

### [EdgeGesture — Real-Time Contactless HCI for Space Missions](https://github.com/labhanshgoyal/EdgeGesture-HCI)
Research project aligned with ISRO's focus on gesture-controlled intelligent interfaces for spacecraft environments. Architected a modular gesture-to-command pipeline achieving 91.7% accuracy and a 0.89 macro F1-score across 11 gesture classes. Designed a 12× space-specific data augmentation pipeline to train a lightweight 4MB CNN-GRU model in 25 epochs. Deployed for live, browser-based real-time inference via Streamlit and WebRTC, hosted on Hugging Face Spaces.
`MediaPipe` · `CNN-GRU` · `OpenCV` · `TensorFlow` · `Edge AI` · `Streamlit` · `WebRTC`

### [Business Entity Resolution — Large-Scale Hybrid Record Matching](https://github.com/labhanshgoyal/business_entity_resolution)
Hybrid record-matching pipeline over 12.5M+ noisy business records from the US, India, and France. Multi-key blocking (K1–K8) cut roughly 22 trillion candidate comparisons down to 250 candidates per entity and reduced runtime by about 58% (~6h → ~2.5h). A LightGBM matcher trained on 24M pairs with 23 string, phonetic, and address features plus dual-thresholding reaches 0.983 holdout F0.5 (98.6% precision, 97.3% recall). Served through a DuckDB + FAISS semantic retrieval backend, a FastAPI service, and a Streamlit demo UI, packaged with Docker and tested with pytest, ruff, and GitHub Actions CI.
`LightGBM` · `DuckDB` · `FAISS` · `FastAPI` · `Streamlit` · `Docker` · `GitHub Actions` · `Entity Resolution`

### [Safety Alignment Classifier — Adversarially Robust Toxicity Detection](https://github.com/labhanshgoyal/Safety-Alignment-Classifier) · [Live demo](https://safety-alignment-classifier.streamlit.app/)
Toxicity classifier built by fine-tuning RoBERTa-base with PyTorch fp16 AMP and adversarial augmentation on 16k Jigsaw comments, reaching 89.50% accuracy (90.23% F1) and cutting missed attacks by 53% (58 → 27 false negatives). A PPO logit-adjustment network trained over 6 text perturbations (typos, insertions, spaCy synonyms, homophones, shuffling, back-translation) lifts accuracy on fully adversarial inputs from 84.70% to 85.90% (87.03% F1). Ships with YAML configs, 22 pytest unit tests, per-attack evaluation plots, and a live Streamlit + Hugging Face Hub inference app.
`RoBERTa` · `HuggingFace Transformers` · `PPO` · `Reinforcement Learning` · `Adversarial Robustness` · `NLP`

### [DeepLab — Semantic Segmentation on VHR Satellite Imagery](https://github.com/labhanshgoyal/DeepLab-VHR-Semantic-Segmentation) · [Live demo](https://deeplab-vhr-semantic-segmentation.streamlit.app/)
Semantic segmentation pipeline comparing four DeepLab architectures (V1, V2, V3, V3+) on the NWPU VHR-10 satellite dataset, reaching 49.5% mIoU across 10 object classes with a PyTorch ResNet-101 backbone. Built as a modular training framework with a CLI interface, mixed precision training (AMP), custom BCE+Dice and Focal loss functions, ONNX export, and a live Streamlit inference app.
`PyTorch` · `DeepLab` · `ResNet-101` · `Semantic Segmentation` · `AMP` · `ONNX` · `Computer Vision`

### [FinSights AI — Stock Analysis with Forecasting and LLM Agents](https://github.com/labhanshgoyal/FinSights-AI) · [Live demo](https://finsights-ai-labhanshgoyal.streamlit.app/)
Streamlit stock-analysis app that combines Prophet forecasting with a machine-learning price-direction model, plus a small multi-agent LLM analyst built with CrewAI that answers questions about a stock using the data the app provides.
`Python` · `Prophet` · `CrewAI` · `Streamlit` · `Plotly`

---

## Background

- **B.Tech Electrical Engineering** — MITS Gwalior · 2023–2027
- **Major Certification in Artificial Intelligence** — IIT Ropar · 2024–2026
  Neural Networks & LLMs · Computer Vision · NLP · Data Science Fundamentals · Prompt Programming
- **ML Research Intern** — MANIT Bhopal · June–July 2026 · Real-Time Contactless HCI for Space Missions (ISRO)
- **Manuscript under peer review** — *A Hybrid CNN-GRU Architecture for Real-Time Hand Gesture Recognition in Microgravity Human-Computer Interaction*, The Journal of Space Safety Engineering (Elsevier)
- I build real systems, not just notebooks — end-to-end pipelines from data to deployed inference.

---

## Get in touch

- labhanshgoyal465@gmail.com
- [LinkedIn — Labhansh Goyal](https://www.linkedin.com/in/labhansh-goyal/)
- [github.com/labhanshgoyal](https://github.com/labhanshgoyal)

Always open to interesting ML problems, internship conversations, and collaboration on applied AI projects.

---

*Open to Internships · Related Roles · Data Science · ML Engineering · Computer Vision · NLP · Edge AI*
