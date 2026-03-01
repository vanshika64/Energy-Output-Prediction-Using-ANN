# 🔥 ANN Regression on Power Plant Energy Output Dataset

## 📌 Project Overview

This project implements a simple Artificial Neural Network (ANN) for regression on the Combined Cycle Power Plant dataset.

The goal is to predict the electrical energy output (PE) based on environmental variables such as:

- Ambient Temperature (AT)
- Exhaust Vacuum (V)
- Ambient Pressure (AP)
- Relative Humidity (RH)

This project demonstrates end-to-end implementation of an ANN using PyTorch.

---

## 🧠 Problem Statement

Given environmental conditions of a power plant, predict the net hourly electrical energy output.

This is a regression problem.

---

## 🗂 Dataset

Dataset: Combined Cycle Power Plant Dataset

Features:
- AT (Ambient Temperature)
- V (Exhaust Vacuum)
- AP (Ambient Pressure)
- RH (Relative Humidity)

Target:
- PE (Energy Output)

---

## ⚙️ Model Architecture

The ANN architecture:

Input Layer (4 features)
→ Linear(4 → 6)
→ ReLU
→ Linear(6 → 6)
→ ReLU
→ Linear(6 → 1)

Loss Function: MSELoss  
Optimizer: Adam  
Learning Rate: 0.001  

---

## 🏋️ Training Details

- Data split: 80% Train / 20% Validation
- Feature scaling using StandardScaler
- Trained for 50 epochs
- Validation monitoring during training

---

## 📊 Results

Model was evaluated using Mean Squared Error (MSE).

Training and validation loss curves were plotted to monitor performance.

## Evaluation
R2 score : 0.9327745191397875