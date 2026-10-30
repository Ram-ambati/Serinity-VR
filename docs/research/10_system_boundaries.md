### SECTION 10: SYSTEM BOUNDARIES: IN-SCOPE AND OUT-OF-SCOPE

```
+-----------------------------------------------------------------------------------+
|                                SYSTEM BOUNDARIES                                  |
+--------------------------------------------------+--------------------------------+
| IN-SCOPE (Engineering Prototype)                 | OUT-OF-SCOPE (Excluded Scope)  |
+--------------------------------------------------+--------------------------------+
| • Unity 3D VR Public Speaking Environment        | • Blood Oxygen (SpO2) Sensing  |
| • PPG (HR/HRV) and GSR Sensor Integration        | • Multi-Channel Research EEG   |
| • Real-Time Python Signal Preprocessing          | • Autonomous Clinical Diagnosis|
| • Rule-Based / ML Arousal Classification         | • Independent Medical Cure     |
| • Closed-Loop Environment Difficulty Scaling     | • Unassisted At-Home Patients  |
| • In-VR Explicit Visual Biofeedback Overlay      | • Universal Disorder Efficacy  |
+--------------------------------------------------+--------------------------------+
```

#### 1. In-Scope Boundaries
* Integration of consumer-grade VR HMDs (e.g., Meta Quest series) with Python/Unity middleware.
* Real-time acquisition and filtering of HR, HRV, and GSR biosignals.
* Implementation of closed-loop adaptive scene scripts in Unity 3D (modulating audience count, proximity, and ambient sound).
* Pilot usability and system latency testing on healthy university student cohorts (\(N = 15 \text{ to } 30\)).

#### 2. Out-of-Scope Boundaries
* **\(\text{SpO}_2\) Monitoring:** Completely excluded due to lack of physiological validity in anxiety feedback.
* **Multi-Channel EEG:** Excluded from the physical hardware build to maintain low cost and rapid setup.
* **Autonomous Clinical Treatment:** The prototype is an experimental engineering tool, not a standalone medical device. It does not provide autonomous clinical diagnoses or replace trained psychotherapists.
* **Universal Clinical Claims:** Excludes claims of clinical efficacy for Complex PTSD, OCD, or severe psychiatric disorders.
