### SECTION 09: PROPOSED SERENITY VR SYSTEM

#### 1. System Overview & Engineering Scope
Serenity VR is framed **not as a novel clinical invention**, but as an **open-source, low-cost integration prototype** designed to investigate closed-loop VR exposure mechanics and test hybrid feedback protocols.

```
+-----------------------------------------------------------------------------------+
|                       SERENITY VR SYSTEM ARCHITECTURE                             |
+-----------------------------------------------------------------------------------+
|  [ Wearable Biosensors ] ----> [ Signal Preprocessing ] ----> [ Arousal Engine ]  |
|   (PPG Heart Rate, GSR)        (Filtering/Artifacts)          (Rule/ML Logic)     |
|                                                                      |            |
|  [ Unity 3D Environment ] <--- [ Adaptive Controller ] <-------------+            |
|   (Audience/Distance/Audio)    (Difficulty Modulation)                            |
|           |                                                                       |
|  [ In-VR Visual Display ] <---- (Explicit Biofeedback Overlay)                     |
+-----------------------------------------------------------------------------------+
```

#### 2. Core Technological Components
* **Sensory Acquisition Layer:** Uses low-cost, wearable Photoplethysmography (PPG) for HR/HRV and palmar Galvanic Skin Response (GSR/EDA) sensors. Multi-channel EEG and \(\text{SpO}_2\) are explicitly excluded to reduce setup friction and eliminate invalid metrics.
* **Signal Processing & Preprocessing Engine:** Python-based pipeline executing real-time bandpass filtering, peak detection, moving-average smoothing, and baseline z-score normalization over rolling 30-second sliding windows.
* **Arousal Classification & Decision Logic:** Rule-based thresholding coupled with a lightweight classifier (e.g., Random Forest or SVM) categorizing user state into **Low, Medium, or High Arousal**.
* **Adaptive VR Controller (Unity 3D Engine):** Modulates exposure parameters dynamically in real time:
  * *High Arousal:* Decreases audience density, increases avatar distance, softens lighting, and activates calming visual pacing cues.
  * *Low Arousal:* Gradually escalates threat intensity (increases audience size, reduces speaker distance, introduces disapproving avatar body language) to sustain inhibitory learning.
* **Hybrid Feedback Protocol (Target Contribution):** Integrates explicit biofeedback visual cues (a subtle breathing ring) during pre-exposure baseline, then transitions to implicit closed-loop scenario adaptation during active exposure to prevent cognitive distraction.
