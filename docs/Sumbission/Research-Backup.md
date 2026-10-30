# Research Backup: Serenity VR

### Problem Area & Problem Statement
**Q: What is the primary problem area and classification?**
A: The system focuses on immediate, real-time anxiety management and relaxation using at-home/in-hospital VR biofeedback. Anxiety disorders affect 301 million people globally, but traditional therapy is inaccessible during an acute anxiety spike. There is a critical need for on-demand VR tools that allow users to manage their anxiety instantly without requiring a psychiatric therapist (WHO, 2023).

**Q: What are the limitations of current systems?**
A: Existing clinical models rely on scheduled therapy sessions, which are useless during a real-time panic attack at home. While standard VR relaxation exists, it is often static and cannot dynamically adjust to the user's real-time emotional state, leading to suboptimal relaxation outcomes (Premkumar et al., 2024).

### 5W2H Analysis
**Q: WHAT are the symptoms of the problem?**
A: Acute autonomic dysregulation (elevated HR, suppressed HRV, heightened GSR) and severe distress. Users lack immediate tools to ground themselves during these sudden spikes.

**Q: WHO is affected most and who is causing the problem?**
A: Primarily affects individuals experiencing acute anxiety or stress, especially young adults. The problem is exacerbated by a healthcare model that gates relief behind therapist appointments, rather than providing accessible, on-demand biofeedback equipment directly in homes and hospitals.

**Q: WHEN and WHERE do the symptoms occur?**
A: Symptoms occur acutely and unpredictably in real-world situations (e.g., at home, work, or in hospitals), disconnected from clinical settings.

**Q: HOW is the process cycle observed?**
A: User feels anxiety $\rightarrow$ Puts on available VR headset $\rightarrow$ Biosignals (PPG/GSR) are read $\rightarrow$ VR environment (e.g., breathing room or nature scene) adapts to physiological state $\rightarrow$ User relaxes in real-time.

**Q: HOW MUCH is the impact?**
A: Anxiety costs over $42 billion annually in the US alone. Bypassing the traditional therapy bottleneck with at-home equipment can dramatically expand access for the 60%+ of people who do not receive timely care (Fayaz Hussain & Reddy, 2026).

### Global and Indian Statistics
**Q: What are the global prevalence and economic impacts?**
A: Anxiety affects 301 million people globally (28.6 million DALYs). 
> *[FLAG] Indian national prevalence and cost data are absent from the provided literature and require verification.*

### Existing Research & VR Therapy Approaches
**Q: What is the efficacy of VR compared to conventional therapy?**
A: VR is highly effective at reducing acute physiological arousal. However, many current VR applications attempt to replicate clinical exposure therapy rather than focusing on accessible, real-time autonomous regulation.

**Q: What are the different VR approaches and their trade-offs?**
A: 
- *Clinical VRET:* Highly regulated, requires a therapist, inaccessible during random panic attacks.
- *VR Relaxation:* Nature scenes and breathing rooms provide rapid stress reduction, which is ideal for real-time autonomous anxiety management without clinical overhead.

### Physiological Signals
**Q: Which physiological signals are useful for VR biofeedback?**
A: 
- **HR/HRV (PPG/ECG):** Tracks autonomic arousal; highly feasible with consumer wearables.
- **GSR/EDA:** Sensitive peripheral index of acute emotional arousal.

**Q: Is Blood Oxygen Saturation ($SpO_2$) a valid metric for anxiety?**
A: **No.** $SpO_2$ stays tightly regulated in healthy populations during psychological anxiety. 
> *[FLAG] Its use as an anxiety metric is scientifically unfounded and must be completely excluded from proposed biofeedback pipelines.*

---

# Literature & System Write-up

### Existing Systems and Limitations
- **Inaccessible During Panic:** Clinical therapy is gated by appointments and useless during real-time panic attacks at home.
- **Static Relaxation:** Current VR relaxation apps are static and do not adapt to the user's live physiological distress, leading to suboptimal calming [16].
- **Impractical Hardware:** Academic adaptive VR models rely on complex multi-sensor arrays (e.g., multi-channel EEG) that are expensive and suffer up to a 22% accuracy drop outside the lab due to motion artifacts [13].
- **Gap:** There is no lightweight, robust VR biofeedback system designed explicitly for real-time autonomous use outside the clinic.

### The Proposed System: Serenity VR
- **Core Function:** An open-source, low-cost VR prototype providing on-demand, autonomous relaxation, bypassing the need for a therapist entirely.
- **Hardware:** Uses lightweight consumer-grade sensors (PPG for HR/HRV and GSR) to continuously monitor autonomic arousal. Invalid metrics like $SpO_2$ are explicitly excluded.
- **Adaptive Biofeedback:** As distress spikes, the VR environment (e.g., breathing room, nature scene) dynamically adapts its visual and auditory pacing to guide the user back to a regulated state.
- **Real-Time Intervention:** Creates an accessible feedback loop directly in homes or hospital waiting rooms exactly when anxiety strikes [4, 16].

---

### Complete References
1. Blum, J., Rockstroh, C., \& Göritz, A. S. (2019). Heart rate variability biofeedback based on slow-paced breathing with immersive virtual reality nature scenery. *Frontiers in Psychology*, 10, 2172. https://doi.org/10.3389/fpsyg.2019.02172
2. Carl, E., Stein, A. T., Levihn-Coon, A., Pogue, J. R., Rothbaum, B., Emmelkamp, P., Asmundson, G. J. G., Carlbring, P., \& Powers, M. B. (2019). Virtual reality exposure therapy for anxiety and related disorders: A meta-analysis of randomized controlled trials. *Journal of Anxiety Disorders*, 61, 27–36. https://doi.org/10.1016/j.janxdis.2018.08.003
3. Donker, T., Cornelisz, I., van Klaveren, C., van Straten, A., Carlbring, P., Cuijpers, P., \& van Gelder, J.-L. (2019). Effectiveness of self-guided app-based virtual reality cognitive behavior therapy for acrophobia: A randomized clinical trial. *JAMA Psychiatry*, 76(7), 682–690. https://doi.org/10.1001/jamapsychiatry.2019.0219
4. Fayaz Hussain, G., \& Reddy, P. C. (2026). Adaptive Virtual Reality Exposure Therapy Using AI-Driven Anxiety Prediction from Physiological and Behavioral Data. *Academic Papers / IRE*, 17(9), 21–44.
5. Fradette, M.-J., Azrak, J., Cousineau, F., Désilets, M., \& Dumais, A. (2025). Real-Time Applications of Biophysiological Markers in Virtual-Reality Exposure Therapy: A Systematic Review. *BioMedInformatics*, 5(3), 48. https://doi.org/10.3390/biomedinformatics5030048
6. Gaggioli, A., Pallavicini, F., Morganti, L., Serino, S., Scaratti, C., Briguglio, M., Crifaci, G., Vetrano, N., Giulintano, A., Bernava, G., \& Riva, G. (2014). Experiential virtual scenarios with real-time monitoring (Interreality) for the management of psychological stress: A block randomized controlled trial. *Journal of Medical Internet Research*, 16(7), e167. https://doi.org/10.2196/jmir.3235
7. Gorini, A., Pallavicini, F., Algeri, D., Repetto, C., Gaggioli, A., \& Riva, G. (2010). Virtual reality in the treatment of generalized anxiety disorders. *Studies in Health Technology and Informatics*, 154, 39–43.
8. Horigome, T., Kurokawa, S., Sawada, K., Kudo, S., Shiga, K., Mimura, M., \& Kishimoto, T. (2020). Virtual reality exposure therapy for social anxiety disorder: A systematic review and meta-analysis. *Psychological Medicine*, 50(15), 2487–2497. https://doi.org/10.1017/S0033291720003785
9. Kothgassner, O. D., Goreis, A., Bauda, I., Ziegenaus, A., Glenk, L. M., \& Felnhofer, A. (2022). Virtual reality biofeedback interventions for treating anxiety: A systematic review, meta-analysis and future perspective. *Wiener Klinische Wochenschrift*, 134(1), 49–59. https://doi.org/10.1007/s00508-021-01991-z
10. Kritikos, J., Alevizopoulos, G., \& Koutsouris, D. (2021). Personalized Virtual Reality Human-Computer Interaction for Psychiatric and Neurological Illnesses: A dynamically adaptive virtual reality environment that changes according to real-time feedback from electrophysiological signal responses. *Frontiers in Human Neuroscience*, 15, 596980. https://doi.org/10.3389/fnhum.2021.596980
11. Lin, X. B., Lee, T.-S., Cheung, Y. B., Ling, J., Poon, S. H., Lim, L., Zhang, H. H., Chin, Z. Y., Wang, C. C., Krishnan, R., \& Guan, C. (2019). Exposure therapy with personalized real-time arousal detection and feedback to alleviate social anxiety symptoms in an analogue adult sample: Pilot proof-of-concept randomized controlled trial. *JMIR Mental Health*, 6(6), e13869. https://doi.org/10.2196/13869
12. Lindner, P., Miloff, A., Fagernäs, S., Andersen, J., Sigeman, M., Andersson, G., Furmark, T., \& Carlbring, P. (2019). Therapist-led and self-led one-session virtual reality exposure therapy for public speaking anxiety with consumer hardware and software: A randomized controlled trial. *Journal of Anxiety Disorders*, 61, 45–54. https://doi.org/10.1016/j.janxdis.2018.07.003
13. Liu, Y., et al. (2026). The application of AI-driven digital phenotyping and interventions in neuropsychiatric disorders. *Frontiers in Psychiatry*, 17, 1907262. https://doi.org/10.3389/fpsyt.2026.1907262
14. Lüddecke, R., \& Felnhofer, A. (2022). Virtual Reality Biofeedback in Health: A Scoping Review. *Applied Psychophysiology and Biofeedback*, 47(1), 1–15. https://doi.org/10.1007/s10484-021-09529-9
15. Okuagu, D., Udofia, N. S., Ogbeh, A. C., \& Dike, I. G. (2026). A Systematic Review of Virtual Reality-Based Exposure Therapy for Anxiety and Phobia Treatment: Current Evidence and Future Directions. *IRE Journals*, 9(10), 1–18. https://doi.org/10.64388/IREV9I10-1716140
16. Premkumar, P., Heym, N., Myers, J. A. C., Formby, P., Battersby, S., Sumich, A. L., \& Brown, D. J. (2024). Augmenting self-guided virtual-reality exposure therapy for social anxiety with biofeedback: A randomised controlled trial. *Frontiers in Psychiatry*, 15, 1467141. https://doi.org/10.3389/fpsyt.2024.1467141
17. Repetto, C., Gaggioli, A., Pallavicini, F., Cipresso, P., Raspelli, S., \& Riva, G. (2011). Virtual reality and mobile phones in the treatment of generalized anxiety disorders: A phase-2 clinical trial. *Personal and Ubiquitous Computing*, 17(2), 253–260. https://doi.org/10.1007/s00779-011-0467-0
18. Zeng, W., Xu, J., Yu, J., \& Chu, X. (2025). Effectiveness of virtual reality therapy in the treatment of anxiety disorders in adolescents and adults: A systematic review and meta-analysis of randomized controlled trials. *Frontiers in Psychiatry*, 16, 1553290. https://doi.org/10.3389/fpsyt.2025.1553290
