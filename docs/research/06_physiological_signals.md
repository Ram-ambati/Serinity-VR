### SECTION 06: PHYSIOLOGICAL SIGNALS: HR, HRV, GSR, EEG, SpO₂

```
+-----------------------------------------------------------------------------------+
|                        PHYSIOLOGICAL SIGNAL MATRIX                                |
+------------------+-----------------------+--------------------+-------------------+
| Signal           | Biological Origin     | Clinical Utility   | VR Feasibility    |
+------------------+-----------------------+--------------------+-------------------+
| HR / PPG / ECG   | Cardiac Autonomic     | Arousal Tracking   | High (Wearables)  |
| HRV (RMSSD/HF)   | Parasympathetic Tone  | Coherence / Stress | High (PPG/Chest)  |
| GSR / EDA        | Sympathetic Sweat     | Acute Fear Spikes  | High (Fingertips) |
| EEG (FAA Index)  | Frontal Cortex Alpha  | Approach/Avoidance | Low-Med (Noise)   |
| SpO2             | Arterial Oxygen Sat.  | INVALID FOR ANX.   | High (NOT VALID)  |
+------------------+-----------------------+--------------------+-------------------+
```

#### 1. Heart Rate (HR) & Heart Rate Variability (HRV)
* **Mechanism:** HR measures cardiac beats per minute, directly reflecting autonomic sympathetic activation during acute fear. HRV evaluates time-domain (RMSSD) and frequency-domain (High Frequency [HF] power) beat-to-beat variations, indexing parasympathetic vagal tone.
* **Clinical Utility:** Elevated HR indicates acute threat reactivity. High HRV represents healthy autonomic flexibility, whereas suppressed HRV signifies stress dysregulation. HRV biofeedback trains slow-paced breathing (~6 breaths/min) to maximize respiratory sinus arrhythmia (RSA) and induce parasympathetic dominance.

#### 2. Galvanic Skin Response (GSR) / Electrodermal Activity (EDA)
* **Mechanism:** Measures electrical skin conductance driven by sympathetic innervation of palmar sweat glands.
* **Clinical Utility:** GSR/EDA is the most sensitive peripheral index of acute emotional arousal and sudden fear spikes during exposure (responding rapidly to phobic stimuli like spiders or heights).

#### 3. Electroencephalography (EEG) & Frontal Alpha Asymmetry (FAA)
* **Mechanism:** Measures spectral cortical electrical activity via scalp electrodes. Frontal Alpha Asymmetry (\(FAA = \ln[\text{Right Alpha}] - \ln[\text{Left Alpha}]\)) serves as an established neurofunctional index.
* **Clinical Utility:** Leftward FAA (higher left frontal cortical activity) reflects approach-oriented motivation and effective emotion regulation, whereas rightward FAA signifies withdrawal, avoidance, and depressive/anxious affect.
* **Implementation Barriers:** Headband motion artifacts, scalp setup friction, sensor calibration drift, high equipment costs, and signal degradation from VR HMD facial pressure.

#### 4. Oculometric & Behavioral Signals
* **Eye Tracking & Pupil Dilation:** Eye tracking fixations measure visual avoidance patterns, while pupil dilation and eye blink rates index cognitive load and sympathetic surge.

#### 5. Scientific Evaluation of Blood Oxygen Saturation (\(\text{SpO}_2\))
> **CRITICAL SCIENTIFIC ERROR / UNFOUNDED CLAIM:**  
> **Across all 13 sources in this notebook, \(\text{SpO}_2\) is NOT established, used, or validated as a physiological feedback marker for anxiety or emotional stress regulation.**

* **Physiological Reality:** Arterial blood oxygen saturation stays tightly regulated between 95%–100% in healthy non-clinical populations during psychological anxiety. Hyperventilation during panic causes arterial hypocapnia (reduced \(p\text{CO}_2\)), not a drop in oxygen saturation.
* **Project Directive:** Serenity VR must completely remove \(\text{SpO}_2\) from its proposed biofeedback pipeline. Relying on \(\text{SpO}_2\) represents an ungrounded assumption that compromises academic credibility.
