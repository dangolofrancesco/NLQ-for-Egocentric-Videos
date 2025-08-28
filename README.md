# Natural Language Queries in Egocentric Videos

This project explores **Natural Language Queries (NLQ)** in egocentric videos using the [Ego4D dataset](https://ego4d-data.org/).  
We implemented and extended **VSLNet** and **VSLBase** for temporal localization of natural language queries, leveraging pre-extracted visual embeddings.

## 📌 Project Highlights
- **Feature Comparison:** Evaluated legacy convolutional features (SlowFast) against modern transformer-based encoders (Omnivore, EgoVLP).  
- **Model Variants:** Studied VSLBase, VSLNet with Query-Guided Highlighting (QGH), and a dual-encoder design.  
- **Pipeline Extension:** Proposed a two-stage **NLQ → Video Question Answering (VideoQA)** approach by integrating [Video-LLaVA](https://github.com/haotian-liu/LLaVA) for free-text answer generation.  
- **Findings:**  
  - EgoVLP features yield the best localization performance thanks to domain alignment and language-aware training.  
  - QGH significantly boosts precision in VSLNet.  
  - NLQ can effectively serve as a scalable preprocessing step for downstream generative VideoQA tasks.

## ⚙️ Implementation
- **Models:** VSLBase, VSLNet, Dual-Encoder VSLNet  
- **Pre-extracted features:** Omnivore, EgoVLP  
- **Training/Evaluation:** Conducted in Google Colab on a single NVIDIA T4 GPU  
- **Metrics:** Recall@k, mIoU, BLEU, ROUGE  


## 👥 Authors

* Sara Cappelletti
* Francesco Pio D’Angolo
* Mario Mattia Sulmonte

---

📖 For more details, see the full report: *Natural Language Queries in Egocentric Videos* (2025).
