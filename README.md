# 🌪️ PrepShield v1.0.0

![version](https://img.shields.io/badge/version-1.0.0-blue)
![license](https://img.shields.io/badge/license-MIT-green)
![status](https://img.shields.io/badge/status-prototype-yellow)

## 🧠 Overview

**PrepShield** is an AI-powered tornado detection and early warning system that analyzes real-time satellite data to detect tornadic activity **faster than the National Weather Service (NWS)**. The system runs in a web browser using **TensorFlow.js** and delivers location-based tornado alerts via a **Firebase-hosted web app**.

This project is being developed for the **Regeneron International Science and Engineering Fair (ISEF) 2026**. The goal is to improve emergency response times and reduce injuries or fatalities caused by severe weather events.

---

## 🔍 Objectives

- Detect tornadoes using real-time GOES-16 and HRRR satellite/radar data
- Train a custom deep learning model for atmospheric pattern recognition
- Deploy the model in-browser using TensorFlow.js
- Display user location and dynamic tornado zones on an interactive map
- Deliver real-time alerts through Firebase

---

## ⚙️ Features

- 🛰️ Integration with Google Earth Engine & NOAA satellite data
- 🧠 AI model trained on labeled tornado vs. non-tornado patches
- 🌐 Firebase cloud functions & web deployment
- 📍 Google Maps with geolocation and live tornado zone visualization
- 📊 Transparent ISEF-style research documentation and logs

---

## 🗂️ Repo Structure

```plaintext
PrepShield/
├── README.md
├── LICENSE
├── requirements.txt
├── docs/
│   ├── abstract.md
│   ├── background_research.md
│   ├── design_methodology.md
│   ├── testing_results.md
│   ├── references.md
│   └── logbook/
├── data/
│   ├── raw_satellite_data/
│   └── processed_patches/
├── notebooks/
│   ├── 01_data_download.ipynb
│   ├── 02_training.ipynb
│   └── 03_evaluation.ipynb
├── src/
│   ├── get_data.py
│   ├── train_model.py
│   └── firebase_integration/
├── models/
│   └── tornado_model_v1.h5
├── web_app/
│   ├── index.html
│   ├── app.js
│   └── style.css
└── isef_files/
    ├── ISEF_Research_Plan_and_Abstract.pdf
    └── Presentation_Script.md

