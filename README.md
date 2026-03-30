# AI in Wearables & Healthcare — Course Activities

> In-class activities from CSCE — AI in Wearables & Healthcare at UNT.
> Topics: mHealth regulation · edge deployment · wearable sensors · lite ML models · live data streaming · MIMIC clinical data.

[![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)](https://python.org)
[![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-purple)](https://ultralytics.com)
[![Course](https://img.shields.io/badge/UNT-AI%20in%20Wearables%20%26%20Healthcare%20Fall%202025-00853E)]()

**Student:** Tarun Sadarla (11804628)

**Instructor:** Prof. Dr. Mahdi Pedram | Fall 2025 | University of North Texas

---

## Course Overview

This course introduced AI applications in wearable devices and healthcare technology, with a strong emphasis on **edge deployment**, **lite models** (TinyML), **battery-constrained hardware**, and **live sensor data**. Activities progressed from regulatory discussions to hands-on hardware (Seeed Studio XIAO nRF52840 Sense) and real clinical datasets (MIMIC-IV).

Key themes:
- mHealth regulation and FDA frameworks for software as a medical device
- Wearable sensor data collection (accelerometer, PPG/pulse)
- Lite model architectures suitable for battery-powered edge devices
- Food image classification with YOLOv8
- MIMIC ICU clinical data analysis

---

## Activity Log

### Activity 1 — FDA and mHealth Regulation
**File:** `activities/activity01_fda_mhealth_regulation.pdf` | 1 page

Discussion questions on the FDA's role in mHealth:
- The FDA treats software as a medical device (SaMD) and faces challenges in monitoring rapidly evolving software
- Suggested additional oversight beyond FDA: independent third-party algorithmic audits, ethical review boards for bias, international harmonisation

---

### Activity 2 — Code Update (Embedded/Arduino)
**File:** `activities/activity02_code_update.pdf` | 6 pages

Updated embedded code for a wearable sensor board. Screenshots of original and updated Arduino/embedded code.

---

### Activity 3 — Dexcom CGM Design Analysis
**File:** `activities/activity03_dexcom_cgm_design.pdf` | 1 page

Analysis of the **Dexcom Continuous Glucose Monitor (CGM)** across multiple levels of design abstraction:
- **Mechanical:** Reusable waterproof transmitter, push-button applicator, precise sensor placement guidance
- **Software/App:** Color-coded real-time glucose display, trend arrows, alerts for hypo/hyperglycemia
- **System:** Bluetooth integration with smartphones and smartwatches, cloud data sync

---

### Activity 4 — Activity Monitor Limitations in Obesity
**File:** `activities/activity04_activity_monitors_obesity.pdf` | 3 pages

Analysis of key limitations of hip-worn and wrist-worn activity monitors in populations with obesity:
- Hip-worn: decreased accuracy due to biomechanical differences (altered gait, postural control)
- Wrist-worn: placement affects signal quality in individuals with higher BMI
- Proposed solution: combined multi-site sensing with subject-specific calibration models

---

### Activity 5 — Accelerometer Data Collection (Seeed XIAO nRF52840)
**File:** `activities/activity05_accelerometer_data_collection.pdf` | 2 pages

**Hardware:** Seeed Studio XIAO nRF52840 Sense (BLE-enabled microcontroller with IMU)

**Data collected in-residence** at 50 Hz sampling frequency for 3 activity types:
- **Sitting:** Stationary on bed
- **Walking:** Regular-pace back-and-forth in common area
- **Stairs:** Ascending and descending between two floors

Included accelerometer signal plots for each activity and a **confusion matrix + classification report** for an on-device activity recognition model.

---

### Activity 6 — Gesture Recognition (Flex & Punch)
**File:** `activities/activity06_gesture_recognition.pdf` | 5 pages

Acceleration plots for two gestures:
- **Flex gesture** (`flex.csv`) — wrist flexion acceleration profile
- **Punch gesture** (`punch.csv`) — punch acceleration profile

Plots show distinct temporal patterns enabling gesture classification from raw accelerometer data.

---

### Activity 7 — Food Image Dataset Collection
**File:** `activities/activity07_food_image_dataset.pdf` | 3 pages

**Device:** Smartphone camera

**Dataset collected:**
- 186 images total
- Multiple food item classes

Used for training a food classification/detection model in subsequent activities.

---

### Activity 8 — Model Parameters and Results
**File:** `activities/activity08_model_params_results.pdf` | 5 pages

Model architecture parameters and training results for the food classification task. Includes sample training data images, model specifications, and performance metrics.

---

### Activity 9 — MIT App Inventor (iPhone)
**File:** `activities/activity09_mit_app_inventor.pdf` | 3 pages

Built a mobile application using **MIT App Inventor**. Submitted on iPhone (as announced in class). Screenshots include:
- **Designer section** — UI layout
- **Blocks section** — event-driven logic blocks

---

### Activity 10 — PPG Pulse Sensor (Ear vs. Finger)
**File:** `activities/activity10_ppg_pulse_sensor.pdf` | 13 pages

Measured **BPM (beats per minute)** and **IBI (inter-beat interval)** using a pulse PPG sensor at two locations under two conditions:

**Condition 1 — Sitting:**
| Location | Avg BPM | Avg IBI (ms) | Signal Range | Notes |
|----------|---------|--------------|--------------|-------|
| Ear | ~73 | ~835 (772–898) | 479–634 | Slightly lower amplitude, more IBI variation |
| Finger | ~75 | ~856 (consistent) | 451–549 | Stronger signal, very stable IBI |

**Condition 2 — Slow Walking:**
| Location | Avg BPM | Avg IBI (ms) | Notes |
|----------|---------|--------------|-------|
| Ear | 94–100 | 450–680 | BPM fluctuates; amplitude drops with motion |
| Finger | 94–95 | 480–662 | Stable BPM; more motion artifacts visible |

**Finding:** Finger sensor provides stronger, more stable signal at rest. During motion, both show increased BPM (94–100 bpm vs ~74 resting) with motion artifacts.

---

### Activity 11 — Grid Search: Embedding Size + Threshold
**File:** `activities/activity11_embedding_grid_search.pdf` | 2 pages

Instead of manual hyperparameter tuning, implemented a **grid search** over:
- **Embedding size:** [8, 10, 12, 14, 16, 18, 20, 24, 28, 32]
- **Threshold:** [0.018 → 0.040] (step 0.001, 23 values)

Total search space: 10 × 23 = 230 combinations. Report includes best parameters found.

---

### Activity 12 — Google Drive Submission
**File:** `activities/activity12_drive_submission.pdf` | 1 page

Public Google Drive link submission for Activity 12 deliverable.

---

### Activity 14 — YOLOv8 Food Detection
**File:** `activities/activity14_yolov8_food_detection.pdf` | 1 page

**Model:** YOLOv8 trained on the food image dataset (Activity 7)

**Overall Results:**
| Metric | Score |
|--------|-------|
| Precision | **0.915** |
| Recall | **0.874** |
| mAP@50 | **0.913** |
| mAP@50-95 | **0.849** |

**Class-wise Performance:**
| Class | Precision | Recall | mAP@50 | mAP@50-95 |
|-------|-----------|--------|--------|-----------|
| Bread | 0.962 | 0.667 | 0.667 | 0.634 |
| Burger | 0.911 | 1.000 | 0.995 | 0.920 |
| (other classes) | ... | ... | ... | ... |

Strong overall performance with >91% mAP@50 across food classes.

---

### Activity 15 — MIMIC ICU Dataset Analysis
**File:** `activities/activity15_mimic_icu_analysis.pdf` | 9 pages

Analysis of **MIMIC-IV** (Medical Information Mart for Intensive Care) ICU data:

1. **MICU (Medical ICU)** admits the highest number of older patients (>89 years) with **>50,000 patients**
2. **Emergency admission** type is the most common with **42,071 admissions**
3. Included visualisations of patient demographics, admission types, and ICU unit distribution

---

## Repository Structure

```
ai-wearables-healthcare/
│
├── README.md
├── .gitignore
│
└── activities/
    ├── activity01_fda_mhealth_regulation.pdf      ← FDA role in mHealth + discussion
    ├── activity02_code_update.pdf                  ← Embedded/Arduino code update
    ├── activity03_dexcom_cgm_design.pdf            ← Dexcom CGM design analysis
    ├── activity04_activity_monitors_obesity.pdf    ← Wearable limitations in obesity
    ├── activity05_accelerometer_data_collection.pdf ← Seeed XIAO: sit/walk/stairs @ 50Hz
    ├── activity06_gesture_recognition.pdf           ← Flex vs punch acceleration plots
    ├── activity07_food_image_dataset.pdf            ← 186 food images via smartphone
    ├── activity08_model_params_results.pdf          ← Model parameters and training results
    ├── activity09_mit_app_inventor.pdf              ← MIT App Inventor (iPhone screenshots)
    ├── activity10_ppg_pulse_sensor.pdf              ← PPG ear vs finger, sit vs walk (BPM/IBI)
    ├── activity11_embedding_grid_search.pdf         ← Grid search: embedding × threshold (230 combos)
    ├── activity12_drive_submission.pdf              ← Google Drive link submission
    ├── activity14_yolov8_food_detection.pdf         ← YOLOv8: mAP@50=0.913, Prec=0.915
    └── activity15_mimic_icu_analysis.pdf            ← MIMIC-IV ICU data (MICU, Emergency admissions)
```

> **Note:** Activity 13 is missing from the available files.

---

*AI in Wearables & Healthcare — University of North Texas, Fall 2025*
*Instructor: Prof. Dr. Mahdi Pedram*
