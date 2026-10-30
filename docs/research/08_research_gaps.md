### SECTION 08: RESEARCH GAPS

Synthesis of the literature reveals five primary unresolved research gaps:

```
+-----------------------------------------------------------------------------------+
|                           IDENTIFIED RESEARCH GAPS                                |
+-----------------------------------------------------------------------------------+
| 1. Subjective-Physiological Disconnect (Objective HR drops != Lower Anxiety)      |
| 2. Domain Shift & Model Degradation (~22% accuracy loss outside lab)              |
| 3. Lack of Signal Processing Standardization (Inconsistent windowing/thresholds)  |
| 4. Small Pilot Samples & Absence of Long-Term RCTs (Short 1-month follow-ups)     |
| 5. Untested Hybrid Feedback Protocols (Explicit vs. Implicit VR sequencing)       |
+-----------------------------------------------------------------------------------+
```

1. **The Subjective-Physiological Disconnect:**  
   Empirical RCTs conclusively show that while biofeedback and adaptive VR successfully down-regulate objective physiological arousal (HR, EDA, FAA), this down-regulation does **not** reliably translate into greater reductions in subjective self-reported anxiety scores (e.g., LSAS, SUDS) compared to standard VRET. In fact, Premkumar et al. (2024) observed that VRET-alone showed a trend toward greater long-term subjective fear reduction at 1-month follow-up because biofeedback visual displays may distract from full cognitive extinction processing.
2. **Domain Shift & Model Generalization Failure:**  
   Machine learning classifiers (SVM, CNN, LSTM) trained on controlled, low-noise laboratory data suffer dramatic performance drops (up to **22% accuracy loss**) when deployed in naturalistic, real-world settings due to motion artifacts, sensor displacement, and environmental noise.
3. **Lack of Signal Processing Standardization:**  
   There is no consensus on optimal biosignal feature extraction windows (e.g., 10-second vs. 60-second HRV windows), baseline calibration protocols, or adaptive threshold hysteresis rules to prevent erratic scene flickering.
4. **Small Sample Sizes & Short Follow-Up Durations:**  
   Existing adaptive VRET literature is dominated by pilot proofs-of-concept (\(N = 10 \text{ to } 50\)) evaluating single-session or 3-session interventions, lacking 6- to 12-month clinical durability trials.
5. **Untested Hybrid Feedback Sequencing:**  
   No study has evaluated a **hybrid feedback protocol** that sequences *explicit biofeedback* (initial phase for conscious interoceptive breathing mastery) followed by *implicit adaptive VRET* (later phase for automated exposure difficulty scaling).
