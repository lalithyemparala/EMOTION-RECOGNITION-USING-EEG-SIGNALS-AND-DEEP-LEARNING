# 🧠 Emotion Recognition Using EEG Signals and Deep Learning

## 📖 Overview
This project is an EEG-based emotion recognition system that uses Deep Learning to classify human emotions. It combines U-Net and LSTM models to analyze brain signals and predict emotional states with high accuracy.

---

## 🎯 Project Objective
The main objective is to develop a real-time emotion recognition system using EEG signals. The model extracts both spatial and temporal features to improve emotion classification performance.

---

## ❓ Problem Statement
EEG signals are noisy, complex, and different for every individual, making emotion recognition difficult. Traditional machine learning methods require manual feature extraction and often produce lower accuracy.

---

## 💡 Proposed Solution
The proposed system combines U-Net and LSTM architectures for better feature learning. Differential Entropy is used for efficient feature extraction, improving accuracy and reducing computational complexity.

---

## ✨ Features
- EEG signal preprocessing and normalization
- Differential Entropy feature extraction
- U-Net for spatial feature learning
- LSTM for temporal sequence learning
- Real-time emotion prediction
- High accuracy and noise robustness

---

## 🏗️ System Architecture
The workflow begins with EEG signal acquisition followed by preprocessing and normalization. Features are extracted using Differential Entropy, then passed through U-Net and LSTM for final emotion classification.

---

## 🔄 Workflow
1. Collect EEG signals from benchmark datasets.
2. Remove noise using filtering techniques.
3. Normalize and segment EEG signals.
4. Extract Differential Entropy features.
5. Learn spatial features using U-Net.
6. Learn temporal features using LSTM.
7. Classify emotions and generate predictions.

---

## 🧠 Algorithms Used
### Bandpass Filtering
Removes unwanted noise and artifacts from EEG signals. It improves signal quality before feature extraction.

### Normalization
Standardizes EEG signal values to improve model performance. It ensures consistent input for deep learning models.

### Differential Entropy
Extracts compact and informative frequency-domain features. It reduces data complexity while preserving important information.

### U-Net
Learns spatial relationships between multiple EEG channels. It captures detailed brain signal patterns effectively.

### LSTM
Learns temporal dependencies from EEG signal sequences. It helps recognize changing emotional states over time.

---

## 😊 Emotion Classes
The system classifies EEG signals into the following emotions:
- Happy 😊
- Sad 😢
- Normal 😐

---

## 🛠️ Technologies Used
- MATLAB
- Signal Processing Toolbox
- Deep Learning Toolbox
- U-Net
- LSTM
- Differential Entropy
- DEAP Dataset
- SEED Dataset

---

## 📂 Dataset
The project uses standard public EEG datasets such as DEAP and SEED. These datasets contain multichannel EEG recordings for emotion recognition research.

---

## 📊 Results
The proposed model achieved approximately 85–90% classification accuracy. It also demonstrated high precision, low inference time, and strong performance across different subjects.

---

## 🚀 Advantages
- High emotion recognition accuracy
- Better spatial and temporal feature learning
- Reduced computational complexity
- Robust against noisy EEG signals
- Suitable for real-time applications

---

## 📈 Applications
- Healthcare monitoring
- Human-Computer Interaction (HCI)
- Mental health analysis
- Smart education systems
- Brain-Computer Interface (BCI)
- Emotion-aware AI systems

---

## 📸 Prototype
The system provides a user interface for EEG signal visualization and emotion prediction. Users can view EEG signals and receive real-time emotion classification results.

---

## 🔬 Novelty
This project integrates U-Net and LSTM into a single hybrid framework for EEG emotion recognition. It also uses Differential Entropy to improve feature representation and model efficiency.

---

## 📚 Future Scope
Future work includes supporting more emotion categories and improving cross-subject generalization. The system can also be deployed as a web or mobile application for real-time use.

---

## 🎓 Project Outcome
The research paper based on this project was accepted for presentation at the IEEE I3ITCON 2026 Conference. The publication demonstrates the practical significance of the proposed approach.

---

## 📖 References
- IEEE Transactions on Pattern Analysis and Machine Intelligence
- IEEE Transactions on Affective Computing
- IEEE Access
- DEAP Dataset
- SEED Dataset

---

## 👨‍💻 Authors
- Ketha Dhatri
- Yemparala Lalith

---

## 🙏 Acknowledgement
We sincerely thank our project guide, faculty members, and SRM Institute of Science and Technology for their continuous support and guidance throughout this project.

---

## 📄 License
This project is developed for educational and research purposes. Feel free to use or modify it with proper attribution.
