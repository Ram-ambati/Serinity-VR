# Serenity VR: Biofeedback-Driven Adaptive VR Therapy
**Course:** Problem Solving in Engineering (IP-3) - Experiential Learning  
**Project Overview:** An immersive, at-home virtual reality environment that uses real-time physiological data (Heart Rate, SpO2) to guide users through panic attacks using closed-loop biofeedback.

---

## MODULE 1: System Scope & Problem Definition

### 1. Scope
- **Super System:** Healthcare and Mental Wellness System
- **Sub System (Problem Area):** Anxiety and Panic Disorder Management System
- **Target Persona:** Urban college students and young tech professionals (18–35) experiencing chronic stress and panic triggers.

### 2. The Baseline Data (The Problem)
- **Data Point A (Treatment Gap & Cost):** 85%–90% of people with anxiety in India receive no formal treatment. There are only ~0.3 psychiatrists per 100,000 people. Private therapy costs Rs. 1,500–3,000 per hour.
- **Data Point B (Wait Times & Dropout):** Average clinical appointment wait times are 2–8 weeks. Over 60% of patients drop out after just 3 talk-therapy sessions because of lack of visible physiological progress.

### 3. Root Cause Analysis (5 Whys)
- Patients drop out because therapy is expensive, slow, and subjective.
- It's subjective because standard therapy lacks real-time biometric sensors.
- Clinical biofeedback equipment costs over Rs. 2 Lakhs and is hospital-bound.
- Consumer smartwatches are passive and don't integrate with active calming environments.
- **Root Cause:** The therapy delivery model is stuck in synchronous, in-person human labor with no scalable, at-home cyber-physical biofeedback mechanism.

### 4. "How Might We" Statements
1. How might we provide an on-demand, at-home immersive VR environment that reduces acute anxiety episodes in under 10 minutes without clinic travel?
2. How might we continuously capture optical PPG biometrics using low-cost hardware (<Rs. 500) and adapt therapeutic pacing in real time?
3. How might we give clinicians objective, longitudinal physiological logs to monitor outpatients?

---

## MODULE 2: Systems Mapping & The Iceberg Model

### 1. The Iceberg Model
- **Events (Visible Tip):** 2–8 weeks clinic waitlists; High therapy dropout; Zero objective vitals recorded during panic attacks.
- **Patterns (Over Time):** Widening treatment gap year-over-year; Panic triggers align with academic/work deadlines; Biweekly sessions are disconnected from actual panic episodes.
- **Structures (Enabling Architecture):** Severe doctor shortage; Synchronous in-person delivery bottleneck; Lack of affordable home biofeedback hardware.
- **Mental Models (Underlying Beliefs):** "Therapy strictly requires doctor co-presence"; "VR is just for gaming, not medicine"; Social stigma ("Anxiety is a weakness").

### 2. Critical Bottlenecks
- **Data Bottleneck:** No real-time physical data flowing between patient and clinician; total reliance on flawed human memory.
- **Process Bottleneck:** Requirement to travel to a physical clinic, whereas panic attacks happen randomly (mostly at home/night).
- **Human Bottleneck:** Absolute shortage of trained mental health professionals.

---

## MODULE 3: Causal Loop Diagrams & Leverage

### 1. System Feedback Loops
- **Reinforcing Loop (R1) - Anxiety Escalation:** Anxiety Symptoms (+) $\rightarrow$ Avoidance Behavior (+) $\rightarrow$ Social Impairment (+) $\rightarrow$ Isolation (+) $\rightarrow$ Worsens Anxiety.
- **Balancing Loop (B1) - Conventional Therapy:** Anxiety Severity (+) $\rightarrow$ Seek Appointment (+) $\rightarrow$ 2–8 Week Wait Period (+) $\rightarrow$ Therapy (-) $\rightarrow$ Reduces Anxiety. *(Ineffective due to massive time delay).*

### 2. System Archetype
- **Primary Fit:** *Shifting the Burden*. Patients rely on quick symptomatic fixes (sedatives, avoidance) instead of the much harder, long-term fundamental solution (learning to self-regulate the nervous system via biofeedback).
- **The Leverage Point:** Injecting an immediate, home-based biofeedback loop the exact moment a panic attack hits, bypassing clinical wait times completely and reversing the avoidance spiral.

---

## MODULE 4: Artificial Progress - Divergent Thinking & Architecture

### 1. Rapid Idea Generation (Brainstorming)
1. **Smart IoT Acupressure Band:** Haptic vibration on the wrist (Symptom Fix).
2. **Tele-Therapy AI Chatbot:** Text agent for triaging (Process Fix).
3. **Serenity VR Adaptive Biofeedback (SELECTED):** VR environment paced by live PPG data (Structural & Mental Model Fix).
4. **Multi-Channel EEG Exoskeleton:** High-end robotic relaxation (Prohibitively Expensive).
5. **Smart Ambient Calming Room:** Thermal cameras and acoustic dampening (Highly Immobile).

### 2. Disciplinary Integration & Solution Architecture
To build Serenity VR, the team merged two domains:
- **ECE Domain (Hardware):** MAX30102 PPG Sensor + ESP32 Microcontroller. Handling low-level $I^2C$ communication, signal filtering, and dual-core interrupt processing.
- **CSE Domain (Software):** Python telemetry daemon + Local Edge AI (Llama-3) + Unity 3D / WebXR. Processing JSON strings, adapting visual breathing shaders, and rendering VR in $<200\text{ms}$ to prevent motion sickness.

---

## MODULE 5: Artificial Progress - Prototyping & Live Validation

### 1. The Core Prototype Build (Hardware Setup)
- **Components:** ESP32-WROOM-32 MCU, MAX30102 optical biosensor, half-size breadboard, 4.7k$\Omega$ $I^2C$ pull-up resistors.
- **Software:** Arduino IDE, `SparkFun_MAX3010x` library, `ArduinoJson`, Python `pyserial`, Unity WebXR.
- **Firmware Strategy:** Dual-core utilization. Core 0 handles 100Hz $I^2C$ sampling and a 4-sample moving-average noise filter. Core 1 formats JSON and streams it over UART serial (115,200 baud).

### 2. The Single Critical Technical Assumption
*"A low-cost optical pulse oximeter sensor connected to an ESP32 can accurately read heart rate and stream that data to our VR environment with an end-to-end latency of under 200 milliseconds, allowing the VR scene to adapt to the user's pulse in real time."*

### 3. Performance Validation & Bench Test Results
Tested across 30,000 data frames, compared against a Beurer PO30 clinical reference oximeter:
- **End-to-End Latency:** Target $\le 200\text{ms}$ $\rightarrow$ **Achieved 42 ms (PASSED)**.
- **Heart Rate Accuracy:** Target $\pm 3\text{ BPM}$ $\rightarrow$ **Achieved $\pm 1.8\text{ BPM}$ (PASSED)**.
- **SpO2 Accuracy:** Target $\pm 2\%$ $\rightarrow$ **Achieved $\pm 0.9\%$ (PASSED)**.
- **System Stability:** Target 0 drops $\rightarrow$ **Achieved 0 drops over 10 mins (PASSED)**.
- **Therapeutic Outcome:** Target $\ge 8\text{ BPM}$ drop $\rightarrow$ **Achieved 18 BPM reduction in 7.5 mins (PASSED)**.

### 4. Technical Insights, Failures & Fixes
- **Insight:** PPG optical sensors are highly sensitive to ambient light and finger twitches. We had to utilize the hardware FIFO buffer and interrupt pin to separate the tiny blood pulse signal from room noise.
- **Failure 1 (Data Bottlenecking):** Standard 100 kHz $I^2C$ bus speed caused total latency to exceed 320ms, making the VR stutter.
  - **The Fix:** Increased the ESP32 $I^2C$ clock speed to **400 kHz Fast Mode**, cutting transfer time by 75\% and dropping latency to 42ms.
- **Failure 2 (Sunlight Interference):** Natural IR light from a window pegged the sensor's ADC at maximum (262,143), completely losing the pulse wave.
  - **The Fix:** Implemented auto-adjusting LED brightness in firmware and 3D-printed a black finger-sleeve to shield the sensor.
- **Remaining Limitation / Next Steps:** Wired finger sensors restrict hand movement in VR. The next iteration will embed the PPG sensor directly into the VR headset's forehead cushion to read the temple artery hands-free.
