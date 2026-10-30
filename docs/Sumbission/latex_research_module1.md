```latex
\documentclass{article}
\usepackage{tikz}
\usetikzlibrary{shapes,arrows.meta,positioning,fit}
\usepackage[margin=1in]{geometry}
\usepackage{tabularx}
\setlength{\parindent}{0pt}
\setlength{\parskip}{0.5em}
\begin{document}

\title{\textbf{A VR-Based System for Anxiety Management Using IoT Sensor Data}}
\date{}
\maketitle
\section*{Research \& Background: Serenity VR}

\textbf{Problem Validation \& Scope}
\begin{itemize}
    \item \textbf{Focus:} Investigating real-time adaptive VR biofeedback for anxiety regulation.
    \item \textbf{Scale:} Anxiety disorders affect approx. 44.9 million people in India, reflecting a 123.5\% increase in prevalence between 1990 and 2023 \cite{GBD2023}.
    \item \textbf{Core Problem:} Access to synchronous clinical therapy during acute, unpredictable anxiety spikes remains structurally bottlenecked.
    \item \textbf{Need:} A low-cost, at-home prototype to explore whether real-time physiological down-regulation can act as a supplemental, autonomous tool.
\end{itemize}

\textbf{Existing Systems \& Research Gaps}
\begin{itemize}
    \item \textbf{Static VR vs. Adaptive VR:} While standard VR relaxation (nature scenes, breathing exercises) demonstrates efficacy, static environments may not optimally align with fluctuating physiological distress \cite{Premkumar2024}.
    \item \textbf{Technical Barriers:} Many adaptive VR systems (e.g., utilizing EEG arrays) are confined to laboratory settings due to hardware cost, computational overhead, and susceptibility to motion artifacts in naturalistic use.
    \item \textbf{Gap:} There is a lack of accessible, consumer-grade (PPG/GSR) adaptive VR prototypes rigorously evaluated for at-home feasibility and real-time stress modulation.
\end{itemize}

\textbf{Proposed Solution: Serenity VR}
\begin{itemize}
    \item \textbf{Function:} A prototype VR biofeedback system designed to explore on-demand, adaptive relaxation outside clinical settings.
    \item \textbf{Hardware:} Lightweight consumer sensors (PPG for HR/HRV and GSR) replacing complex arrays. (Note: $SpO_2$ is explicitly excluded as it is scientifically invalid for indexing psychological anxiety).
    \item \textbf{Adaptive Pacing:} VR environments (e.g., breathing room) programmatically adjust pacing based on real-time autonomic distress indicators.
    \item \textbf{Impact Goal:} To investigate the feasibility of providing an immediate, accessible supplemental tool for anxiety management when therapists are unavailable.
\end{itemize}

\textbf{Key References}
\begin{enumerate}
    \item Blum, J., Rockstroh, C., \& Göritz, A. S. (2019). Heart rate variability biofeedback based on slow-paced breathing with immersive virtual reality nature scenery. \textit{Frontiers in Psychology}, 10, 2172.
    \item Global Burden of Disease (GBD) Study (2023). India State-Level Disease Burden Initiative.
    \item Premkumar, P., et al. (2024). Augmenting self-guided virtual-reality exposure therapy for social anxiety with biofeedback: A randomised controlled trial. \textit{Frontiers in Psychiatry}, 15, 1467141.
\end{enumerate}

\vspace{1em}\hrule\vspace{1em}

\section*{Module 1: Drafting the Project Informatics Document (PID)}
\textbf{Scoping Real-World Challenges and Building the Project Informatics Document}

\vspace{1em}

\textbf{Affected System (Problem Area) Selection}

\textbf{Q: Select a Super System} \\
A: Healthcare and Mental Wellness System

\textbf{Q: Select a Specific Sub System (Problem Area) to focus on:} \\
A: Adaptive Virtual Reality Biofeedback for Anxiety Regulation

\textbf{Q: Problem Area if identified (Describe the local pain point in 2-3 sentences):} \\
A: The delivery of clinical therapy for anxiety disorders is inherently synchronous, rendering it inaccessible during sudden, acute panic episodes at home. There is a need to investigate whether lightweight, adaptive VR biofeedback prototypes can serve as effective, immediate supplemental tools for autonomous physiological down-regulation when clinical care is unavailable.

\vspace{1em}\hrule\vspace{1em}

\textbf{Study the System where the problem is observed (5W2H)}

\textbf{Q: WHAT is/are the SYMPTOMs (Effect) of the problem observed?} \\
A: Acute autonomic dysregulation (e.g., elevated Heart Rate, suppressed HRV, heightened Galvanic Skin Response) paired with severe subjective distress \cite{Premkumar2024}. Patients lack adaptive, real-time interventions to assist in grounding themselves during these acute spikes.

\textbf{Q: WHO is affected most by the problem? (Stakeholder group 1) (List all)} \\
A: 
\begin{itemize}
    \item Individuals managing diagnosed anxiety or panic disorders (e.g., the $\sim$44.9 million affected in India) \cite{GBD2023}.
    \item Young adults and college students experiencing high-stress evaluative environments.
    \item Outpatients seeking supplemental, at-home symptom management tools between scheduled therapy sessions.
\end{itemize}

\textbf{Q: WHO is Causing the Problem? (List all if applicable) (Stakeholder Group 2)} \\
A: 
\begin{itemize}
    \item Systemic healthcare structural constraints (e.g., severe shortages of trained mental health professionals leading to appointment bottlenecks).
    \item Technological integration gaps: The high cost and complexity of clinical-grade biofeedback hardware prevent its translation into accessible consumer use.
\end{itemize}

\textbf{Q: WHEN (Time patterns) is the Symptom happening? (Should contrast with the times when the symptoms are not occurring)} \\
A: Symptoms frequently occur unpredictably in real-world contexts (e.g., at night, before high-stress tasks, or during transit). This contrasts with the scheduled, low-stress environments of a clinician's office (e.g., biweekly appointments) where the patient is typically already at baseline.

\textbf{Q: WHERE (Space context) is/are the symptoms observed? (Should eliminate the locations where the problem does not occur)} \\
A: Symptoms manifest acutely in naturalistic, everyday environments (homes, workplaces, public spaces). While they do occur in clinics, the core issue is the absence of immediate therapeutic tools in the decentralized spaces where patients spend the majority of their time.

\textbf{Q: HOW is the process cycle observed? (How does the information or data move from one state to another?) (Draw a life cycle diagram or a flow chart)} \\
A: 
\begin{figure}[h]
\centering
\begin{tikzpicture}[
  node distance=1.5cm and 1cm,
  box/.style={rectangle, draw, rounded corners, text width=3cm, align=center, minimum height=1.2cm},
  arrow/.style={thick, ->, >=Latex}
]
\node[box] (input) {Input\\(User Physiological Signals: PPG/GSR)};
\node[box, right=of input] (processing) {Processing\\(MCU signal filtering \& anomaly detection)};
\node[box, right=of processing] (output) {Output\\(VR Environment dynamically adjusts pacing)};
\node[box, below=of processing] (feedback) {Feedback\\(User visually/auditorily perceives adaptation)};

\draw[arrow] (input) -- (processing);
\draw[arrow] (processing) -- (output);
\draw[arrow] (output.south) |- (feedback.east);
\draw[arrow] (feedback.west) -| (input.south);
\end{tikzpicture}
\caption{System Process Flowchart}
\end{figure}

\textbf{Q: HOW MUCH is the impact? Each claim above must be backed by the data/statistics. Provide count and cost.} \\
A: Anxiety disorders affect approximately 44.9 million people in India, accounting for $\sim$3.3\% of the population (Count) \cite{GBD2023}. The GBD Study 2023 indicates a 123.5\% increase in prevalence between 1990 and 2023. Globally, anxiety incurs over \$42 billion annually in healthcare and lost productivity costs (Cost). Providing early, autonomous intervention could mitigate a portion of this escalating burden.

\vspace{1em}\hrule\vspace{1em}

\textbf{Write the Problem Statement (preliminary)}

\textbf{Q: State the Problem in less than 100 words.} \\
A: Anxiety disorders affect approximately 44.9 million Indians, yet traditional clinical therapy remains structurally inaccessible during acute, unpredictable panic episodes at home. While standard VR relaxation offers symptomatic relief, it is static and does not respond to fluctuating autonomic distress. Furthermore, existing adaptive biofeedback systems rely on complex, prohibitively expensive clinical hardware. There is a critical research need to investigate whether a lightweight, consumer-grade (PPG/GSR) adaptive VR prototype can feasibly serve as a supplemental, real-time intervention for autonomous physiological down-regulation.

\vspace{1em}\hrule\vspace{1em}

\textbf{Define the System \& Define the System Boundary (Scope)}

% ======================================================================
% [img 1] System Map & Boundary (Module 1)
% ======================================================================
\begin{figure}[h]
\centering
\begin{tikzpicture}[
  node distance=2cm and 2.5cm,
  box/.style={rectangle, draw, rounded corners, text width=3.2cm, align=center, minimum height=1.5cm},
  boundary/.style={draw, dashed, red, thick, inner sep=0.5cm, rounded corners},
  out/.style={rectangle, draw, dotted, text width=3.2cm, align=center, minimum height=1.5cm, fill=gray!10}
]

% Scope Nodes
\node[box] (patient) {Patient\\(Anxiety Sufferer)};
\node[box, right=of patient] (sensors) {Consumer Sensors\\(PPG / GSR Input)};
\node[box, below=of sensors] (vr) {Serenity VR\\(Adaptive Engine)};
\node[box, left=of vr] (outcome) {Regulated State\\(Physiological Output)};

% Out of scope
\node[out, above=of sensors] (clinic) {Physical Clinic\\(Out of Scope)};
\node[out, right=of sensors] (meds) {Pharmacotherapy\\(Out of Scope)};

% Arrows
\draw[-Latex, thick] (patient) -- (sensors);
\draw[-Latex, thick] (sensors) -- (vr);
\draw[-Latex, thick] (vr) -- (outcome);
\draw[-Latex, thick] (outcome) -- (patient);

% System Boundary (Scope)
\node[boundary, fit=(patient)(vr)(sensors)(outcome)] (scope) {};
\node[above right, text=red] at (scope.south west) {System Boundary (In-Scope Components)};

\end{tikzpicture}
\caption{System Boundary and Components Map}
\end{figure}

\vspace{1em}\hrule\vspace{1em}

\textbf{Stakeholder Map}

\textbf{Primary Stakeholder Map}

\textbf{1 Stakeholder:} Individuals with Anxiety Disorders \\
\textbf{Needs:} Affordable, immediately accessible, and non-stigmatizing tools that provide real-time guidance to help regulate autonomic arousal during acute stress spikes at home.

\textbf{2 Stakeholder:} Healthcare Providers \& Clinicians \\
\textbf{Needs:} Supplemental, evidence-based at-home interventions that safely bridge the gap between clinical appointments without posing risks of distress escalation or replacing professional medical advice.

\textbf{3 Stakeholder:} Immersive Healthcare Technologists \\
\textbf{Needs:} Scalable architectures and robust signal processing pipelines capable of extracting clean physiological data (PPG/GSR) from consumer-grade sensors in naturalistic environments.

\vspace{1em}\hrule\vspace{1em}

\textbf{Quantitative Baseline Data:}

\textbf{1 Data Point A (Global anxiety burden):} \\
According to the World Health Organization (WHO), approximately 359 million people worldwide experienced anxiety disorders in 2021. Anxiety can interfere with daily activities and quality of life, highlighting the need for accessible support options. (Source: https://www.who.int/news-room/fact-sheets/detail/anxiety-disorders)

\textbf{2 Data Point B (Virtual reality for anxiety management):} \\
A 2023 systematic review and meta-analysis examined 17 studies involving 827 participants. VR interventions showed significantly lower anxiety symptoms than passive control conditions, although results varied between studies. (Source: https://pubmed.ncbi.nlm.nih.gov/37453405/)

\vspace{1em}\hrule\vspace{1em}

\textbf{State “How Might We…”}

\textbf{1 How Might We} prototype an on-demand VR relaxation environment that dynamically adapts its pacing to a user's real-time autonomic arousal?

\textbf{2 How Might We} utilize lightweight, consumer-grade sensors (PPG and GSR) to filter motion artifacts and extract reliable biofeedback signals in non-clinical settings?

\textbf{3 How Might We} design the VR intervention to safely serve as a supplemental, autonomous grounding tool without attempting to replace professional psychiatric therapy?

\newpage
\section*{Module 2: Systems Mapping \& Root Cause Analysis}

\textbf{Quantitative Baseline Data (Module 2)}

\textbf{3 Data Point C (Anxiety in hospital patients):} \\
A systematic review and meta-analysis of eight studies involving 459 cancer patients undergoing chemotherapy found that VR reduced anxiety compared with standard care. However, the evidence quality was very low, and results varied considerably. (Source: https://pubmed.ncbi.nlm.nih.gov/37290160/)

\textbf{4 Data Point D (Physiological monitoring):} \\
The MAX30102 is an optical sensor capable of measuring heart rate and blood oxygen saturation (SpO₂). In SerenityVR, it can provide physiological readings for monitoring changes during relaxation sessions. These readings alone cannot confirm anxiety or diagnose an anxiety disorder. (Source: https://www.analog.com/en/products/max30102.html)

\vspace{1em}\hrule\vspace{1em}

\textbf{Zoom in to Your Scope Area}

\textbf{Q: Identify Events} \\
\textbf{A:} 
\begin{itemize}
\item Patients experience acute distress at home between scheduled appointments.
\item Dropouts from traditional therapy formats due to lack of immediate, visible coping mechanisms.
\item Inconsistent symptom logging reliant solely on subjective memory.
\end{itemize}

\textbf{Q: Identify Patterns (Over Time)} \\
\textbf{A:} 
\begin{itemize}
\item Panic triggers consistently align with unpredictable daily stressors.
\item As stressors compound over time, patients who lack immediate grounding tools experience worsening symptom severity.
\item Academic adaptive VR solutions remain perpetually stuck in lab settings due to hardware constraints.
\end{itemize}

\vspace{1em}\hrule\vspace{1em}

\textbf{The Iceberg Model Diagram}

\begin{figure}[h]
\centering
\begin{tikzpicture}
% Define colors
\definecolor{water}{RGB}{173,216,230}
\definecolor{ice1}{RGB}{224,255,255}
\definecolor{ice2}{RGB}{176,224,230}
\definecolor{ice3}{RGB}{135,206,235}
\definecolor{ice4}{RGB}{70,130,180}

% Level 1: Events (Top tip)
\filldraw[fill=ice1, draw=black, thick] (-1.5, 2) -- (0, 5) -- (1.5, 2) -- cycle;
\node[align=center] at (0, 3) {\textbf{EVENTS}\\At-home distress, Dropouts};

% Water line
\draw[blue, thick, dashed] (-5, 2) -- (5, 2) node[right, text=black] {Visibility Line};

% Level 2: Patterns
\filldraw[fill=ice2, draw=black, thick] (-2.5, -0.5) -- (-1.5, 2) -- (1.5, 2) -- (2.5, -0.5) -- cycle;
\node[align=center] at (0, 0.75) {\textbf{PATTERNS}\\Compounding stressors without immediate tools};

% Level 3: Structures
\filldraw[fill=ice3, draw=black, thick] (-3.5, -3) -- (-2.5, -0.5) -- (2.5, -0.5) -- (3.5, -3) -- cycle;
\node[align=center] at (0, -1.75) {\textbf{STRUCTURES}\\Synchronous delivery model; Inaccessible hardware};

% Level 4: Mental Models
\filldraw[fill=ice4, draw=black, thick] (-4.5, -5.5) -- (-3.5, -3) -- (3.5, -3) -- (4.5, -5.5) -- cycle;
\node[align=center, text=white] at (0, -4.25) {\textbf{MENTAL MODELS}\\``Biofeedback requires clinical-grade multi-sensor arrays''};

\end{tikzpicture}
\caption{The Iceberg Model: Anxiety Management System}
\end{figure}

\vspace{1em}\hrule\vspace{1em}

\textbf{Map the Process \& Lifecycle from the perspective of each stakeholder}

\textbf{Stakeholder Group 1: Individuals with Anxiety Disorders} \\
\textbf{Q: Process \& Lifecycle} \\
\textbf{A:} 
\begin{itemize}
\item Process: Experiences panic trigger $\rightarrow$ Lacks immediate grounding tools $\rightarrow$ Waits for scheduled clinical appointment $\rightarrow$ Discusses past event from memory.
\item Lifecycle: Repeats cyclically as unpredictable stressors occur between therapy sessions.
\end{itemize}

\textbf{Stakeholder Group 2: Healthcare Providers \& Clinicians} \\
\textbf{Q: Process \& Lifecycle} \\
\textbf{A:} 
\begin{itemize}
\item Process: Patient arrives for scheduled session $\rightarrow$ Clinician relies on subjective patient recall $\rightarrow$ Adjusts treatment plan without objective real-time physiological logs.
\item Lifecycle: Repeats biweekly or monthly with gaps in continuous objective data.
\end{itemize}

\textbf{Stakeholder Group 3: Immersive Healthcare Technologists} \\
\textbf{Q: Process \& Lifecycle} \\
\textbf{A:} 
\begin{itemize}
\item Process: Develops VR interventions $\rightarrow$ Encounters high costs for clinical sensors $\rightarrow$ Confines studies to laboratories $\rightarrow$ Struggles to deploy adaptive VR in naturalistic home settings.
\item Lifecycle: Continuous cycle of high-fidelity lab research that fails to scale to consumer access.
\end{itemize}

\vspace{1em}\hrule\vspace{1em}

\textbf{Identify the System Structure}

\textbf{Q: Structures} \\
\textbf{A:} 
\begin{itemize}
\item The inherently synchronous, location-bound delivery model of clinical care.
\item The high cost and complexity of existing clinical biofeedback equipment preventing at-home integration.
\end{itemize}

\vspace{1em}\hrule\vspace{1em}

\textbf{Explore Mental Models}

\textbf{Q: Mental Models (Underlying Beliefs)} \\
\textbf{A:} 
\begin{itemize}
\item "Adaptive biofeedback is only feasible using expensive, clinical-grade sensor arrays."
\item "VR relaxation is limited to static, non-responsive 360-degree videos."
\end{itemize}

\vspace{1em}\hrule\vspace{1em}

\textbf{Review Your Project}

\textbf{Q: Key Data bottleneck identified} \\
A: Lack of accessible, real-time physiological data (PPG/GSR) captured during acute, real-world panic episodes.

\textbf{Q: Key Process bottleneck identified} \\
A: The geographic and temporal delay between an unpredictable anxiety spike and a scheduled therapeutic intervention.

\textbf{Q: Key Human bottleneck identified} \\
A: The limited scalability of synchronous psychiatric labor during sudden at-home panic attacks.

\vspace{1em}\hrule\vspace{1em}

\textbf{Reviewing your "How Might we…" statement from Module 1}

\textbf{Q: How does your proposed HMW fix the bottlenecks?} \\
\textbf{A:} 
\begin{itemize}
\item The HMW proposing an on-demand adaptive VR prototype targets the \textbf{Process Bottleneck} by exploring an immediate, at-home supplemental grounding tool.
\item The HMW proposing consumer-grade PPG/GSR sensors targets the \textbf{Data Bottleneck} by filtering motion artifacts to capture real-time physiological metrics outside the clinic.
\end{itemize}

\vspace{1em}\hrule\vspace{1em}

\textbf{Complete the System Map}

\textbf{Q: Revise the system map with the new information discovered in Module 2.} \\
A: The revised system map now explicitly highlights the process and data bottlenecks to show where the structural gaps exist, pointing directly to where the Serenity VR prototype acts as a supplement.

\begin{figure}[h]
\centering
\begin{tikzpicture}[
  node distance=2cm and 2.5cm,
  box/.style={rectangle, draw, rounded corners, text width=3.5cm, align=center, minimum height=1.5cm},
  boundary/.style={draw, dashed, red, thick, inner sep=0.5cm, rounded corners},
  bottleneck/.style={draw, fill=red!20, text=red, font=\bfseries\small, align=center}
]

% Nodes
\node[box] (patient) {Patient\\(Anxiety Sufferer)};
\node[box, left=of patient] (trigger) {Acute Panic\\(Real-World Spikes)};
\node[box, below=of patient] (vr) {Serenity VR\\(Adaptive Prototype)};
\node[box, right=of patient] (clinic) {Physical Clinic\\(Scheduled Appt)};

% Bottlenecks
\node[bottleneck, above=0.1cm of clinic] (b_process) {PROCESS BOTTLENECK\\(Temporal Delay)};
\node[bottleneck, right=0.1cm of vr] (b_data) {DATA BOTTLENECK\\(Solved by PPG/GSR)};

% Arrows
\draw[-Latex, thick] (trigger) -- node[above] {Causes} (patient);
\draw[-Latex, thick, red] (patient) -- node[above, text=red] {Wait Time} (clinic);
\draw[-Latex, thick, blue] (patient) -- node[left] {Uses for immediate relief} (vr);

% System Boundary (Scope)
\node[boundary, fit=(patient)(vr)] (scope) {};
\node[above right, text=red] at (scope.south west) {System Scope (At-Home Supplement)};

\end{tikzpicture}
\caption{Revised System Map with Bottlenecks (Module 2)}
\end{figure}

\newpage
\section*{Module 3: Causal Loop Diagrams \& Leverage Points}

\textbf{Quantitative Baseline Data (Module 3)}

\textbf{5 Data Point E (Home-based VR relaxation):} \\
A randomized crossover trial involving 50 patients receiving outpatient psychiatric care investigated VR relaxation using immersive nature videos and interactive elements. Participants used VR relaxation and standard relaxation exercises at home, supporting the exploration of home-based VR relaxation. (Source: https://pmc.ncbi.nlm.nih.gov/articles/PMC7846446/)

\textbf{6 Data Point F (VR for hospitalized patients):} \\
A randomized clinical trial involving 44 hospitalized patients with COVID-19 investigated a VR session designed to promote relaxation and distraction. The intervention group showed improvements in anxiety and several other symptoms, suggesting that VR relaxation may be worth exploring in hospital settings. (Source: https://pmc.ncbi.nlm.nih.gov/articles/PMC9143462/)

\vspace{1em}\hrule\vspace{1em}

\textbf{Identifying Feedback Loops}

\textbf{Q: Find the Reinforcing Loop (R)} \\
\textbf{A:} \\
\textbf{R1 (Anxiety Escalation):} 
\textit{Explanation:} As symptoms worsen unpredictably, patients who lack immediate coping tools may experience heightened distress, which can increase anticipatory anxiety and fuel a cycle of escalating arousal.

\textbf{Q: Find the Balancing Loop (B)} \\
\textbf{A:} \\
\textbf{B1 (Synchronous Therapy Intervention):} 
\textit{Explanation:} This loop stabilizes the system by providing clinical treatment; however, its balancing effect is delayed by the wait time between an acute panic episode and the scheduled appointment.

\textbf{Q: Locate the leverage point} \\
\textbf{A:} \\
The leverage point is the temporal gap between experiencing acute distress and accessing grounding tools. The intervention is to introduce an autonomous, home-based biofeedback prototype to provide immediate, real-time physiological down-regulation assistance precisely when the spike occurs.

\vspace{1em}\hrule\vspace{1em}

\textbf{Matching the System Archetype}

\textbf{Q: Which archetype best describes your system problem?} \\
\textbf{A:} \\
\textbf{Shifting the Burden}

\textbf{Q: Why does this archetype fit your problem?} \\
\textbf{A:} \\
Because patients may rely on quick, symptomatic fixes (e.g., avoidance behaviors or static distraction apps) to manage immediate distress during the delay before a clinical appointment. While these provide temporary relief (the "burden"), the fundamental solution—learning to actively self-regulate autonomic arousal via adaptive biofeedback—remains inaccessible at home.

\vspace{1em}\hrule\vspace{1em}

\begin{figure}[h]
\centering
\begin{tikzpicture}[
  var/.style={align=center, font=\bfseries},
  >=Latex
]

% Nodes
\node[var] (anxiety) at (-4, 0) {Anxiety Severity};

% R1 Nodes
\node[var] (avoid) at (-1, 2.5) {Avoidance Behavior};
\node[var] (impair) at (3, 2.5) {Social Impairment};
\node[var] (isolate) at (4, 0.5) {Anticipatory Anxiety};

% B1 Nodes
\node[var] (seek) at (-1, -2.5) {Seek Appointment};
\node[var] (wait) at (3, -2.5) {Temporal Delay (Wait)};
\node[var] (therapy) at (4, -0.5) {Clinical Therapy};

% R1 Arrows
\draw[->, thick, bend left=15] (anxiety) to node[above left] {+} (avoid);
\draw[->, thick, bend left=15] (avoid) to node[above] {+} (impair);
\draw[->, thick, bend left=15] (impair) to node[right] {+} (isolate);
\draw[->, thick, bend left=15] (isolate) to node[above] {+} (anxiety);
\node[text=red, font=\Large\bfseries] at (1.5, 1.5) {R1 (Escalation)};

% B1 Arrows
\draw[->, thick, bend right=15] (anxiety) to node[below left] {+} (seek);
\draw[->, thick, bend right=15] (seek) to node[below] {+} (wait);
\draw[->, thick, bend right=15] (wait) to node[right] {+} (therapy);
\draw[->, thick, bend right=15] (therapy) to node[below] {-} (anxiety);
\node[text=blue, font=\Large\bfseries] at (1.5, -1.5) {B1 (Delayed Fix)};

% Leverage Point
\node[draw, red, thick, rounded corners, align=center, fill=white] (vr) at (0, 0) {\textbf{LEVERAGE POINT}\\Adaptive VR Prototype};
\draw[->, dashed, red, ultra thick] (vr) -- node[above] {-} (anxiety);

\end{tikzpicture}
\caption{Causal Loop Diagram: Shifting the Burden Archetype}
\end{figure}

\newpage
\section*{Module 4: Divergent Thinking \& Convergence}

\textbf{Divergent Thinking – Generate Multiple Rapid Solutions}

\textbf{Q: Generate Multiple Rapid Solutions (Ideas)} \\
\textbf{A:} 
\textbf{Idea 1:} Smart IoT Acupressure Band (Haptic vibration on the wrist)
\begin{itemize}
\item \textit{Symptom Solved:} Immediate physical tension.
\item \textit{Remaining Symptoms:} Does not train the nervous system for long-term regulation.
\item \textit{Nature of Solution:} New Product.
\item \textit{Leverage Point:} Treating the Symptom (Event Fix).
\end{itemize}

\textbf{Idea 2:} Tele-Therapy AI Chatbot (Text agent for triaging)
\begin{itemize}
\item \textit{Symptom Solved:} Provides immediate text support to anxious users.
\item \textit{Remaining Symptoms:} Texting during a severe panic attack is difficult; lacks biometric feedback.
\item \textit{Nature of Solution:} New Process.
\item \textit{Leverage Point:} Process Fix (Structural).
\end{itemize}

\textbf{Idea 3:} Serenity VR Adaptive Biofeedback (VR environment paced by live PPG data)
\begin{itemize}
\item \textit{Symptom Solved:} Provides an immediate, supplemental grounding tool.
\item \textit{Remaining Symptoms:} Cannot prescribe medical drugs or replace a therapist.
\item \textit{Nature of Solution:} New Product / New Process.
\item \textit{Leverage Point:} Structural Fix (Provides autonomous supplementary care).
\end{itemize}

\textbf{Idea 4:} Multi-Channel EEG Exoskeleton
\begin{itemize}
\item \textit{Symptom Solved:} High-end robotic physical relaxation.
\item \textit{Remaining Symptoms:} Prohibitively expensive and immobile for standard users.
\item \textit{Nature of Solution:} New Product.
\item \textit{Leverage Point:} Structural Fix (but fails feasibility).
\end{itemize}

\textbf{Idea 5:} Smart Ambient Calming Room
\begin{itemize}
\item \textit{Symptom Solved:} Environmental stress reduction via thermal cameras and acoustics.
\item \textit{Remaining Symptoms:} Highly immobile, cannot be used anywhere except the dedicated room.
\item \textit{Nature of Solution:} New Product.
\item \textit{Leverage Point:} Structural Fix.
\end{itemize}

\vspace{1em}\hrule\vspace{1em}

\textbf{Convergence - Impact Metrics}

\textbf{Q: Plot the Ideas on the Impact-Implementation Matrix} \\
\textbf{A:} 
\begin{itemize}
\item \textbf{Bottom-Left (Low Impact, Event/Symptom Fix):} Idea 1 (Acupressure Band)
\item \textbf{Middle (Medium Impact, Process/Structural Fix):} Idea 2 (Chatbot), Idea 5 (Calming Room)
\item \textbf{Top-Middle (High Impact, Structural Fix):} Idea 4 (EEG Exoskeleton)
\item \textbf{Top-Right (High Impact, Mental Model/Behavioral Change):} \textbf{Idea 3 (Serenity VR - Selected)}
\end{itemize}

\begin{figure}[h]
\centering
\begin{tikzpicture}
% Axes
\draw[thick, ->] (0,0) -- (8,0) node[right] {Feasibility / Implementation Ease};
\draw[thick, ->] (0,0) -- (0,8) node[above] {Impact / Value};

% Grid lines
\draw[dashed, gray] (4,0) -- (4,8);
\draw[dashed, gray] (0,4) -- (8,4);

% Quadrant labels
\node[text=gray, font=\bfseries] at (2,7) {High Impact, Low Ease};
\node[text=gray, font=\bfseries] at (6,7) {High Impact, High Ease};
\node[text=gray, font=\bfseries] at (2,1.5) {Low Impact, Low Ease};
\node[text=gray, font=\bfseries] at (6,1.5) {Low Impact, High Ease};

% Plot Ideas
\node[circle, draw, fill=red!20, font=\bfseries] (i1) at (2, 2.5) {Idea 1};
\node[circle, draw, fill=yellow!20, font=\bfseries] (i2) at (5.5, 3) {Idea 2};
\node[circle, draw, fill=yellow!20, font=\bfseries] (i5) at (6.5, 2) {Idea 5};
\node[circle, draw, fill=orange!20, font=\bfseries] (i4) at (3, 6) {Idea 4};
\node[rectangle, draw, fill=green!40, rounded corners, font=\bfseries, inner sep=4pt, thick, align=center] (i3) at (6.5, 6) {Idea 3\\(Selected)};

\end{tikzpicture}
\caption{Convergence Matrix: Impact vs Feasibility}
\end{figure}

\textbf{Q: List selected converged solutions based on the Impact Metrics. Which idea have you selected and why?} \\
\textbf{A:} \\
\textbf{Selected Solution: Idea 3 (Serenity VR Adaptive Biofeedback)} \\
\textit{Reasoning:} Based on the Impact-Feasibility Metrics, Idea 3 is highly impactful (provides a supplemental grounding tool that bridges the temporal delay bottleneck) and highly feasible using low-cost consumer hardware. It offers a fundamental, long-term exploration tool rather than a superficial symptom fix, scoring highest in the top-right quadrant.

\vspace{1em}\hrule\vspace{1em}

\textbf{Disciplinary Integration \& Solution Architecture}

\textbf{Q: Show how at least two different engineering domains interact via your solution.} \\
\textbf{A:} \\
\textbf{Engineering Domain 1 (ECE/Hardware):}
\begin{itemize}
\item \textit{Competency required:} Utilizing the MAX30102 PPG Biosensor and ESP32 Microcontroller. This domain handles low-level I2C communication, signal filtering to remove motion artifacts, and dual-core processing to extract a clean pulse wave from raw optical noise.
\end{itemize}

\textbf{Engineering Domain 2 (CSE/Software):}
\begin{itemize}
\item \textit{Competency required:} A Python telemetry daemon and Unity 3D / WebXR environment. This domain processes the incoming JSON telemetry strings, adapts visual breathing shaders in VR proportionally to the user's autonomic arousal, and renders the environment seamlessly.
\end{itemize}

\vspace{1em}\hrule\vspace{1em}

\textbf{Proposed System Architecture/Block Diagram}

\begin{figure}[h]
\centering
\begin{tikzpicture}[
  box/.style={draw, rectangle, rounded corners, fill=blue!10, minimum height=1.5cm, text width=2.5cm, align=center, font=\small},
  arrow/.style={thick, ->, >=Latex}
]

\node[box, fill=green!10] (patient) at (0,0) {Patient Finger\\(Pulse Signal)};
\node[box, fill=orange!10] (hardware) at (3.5,0) {Hardware\\ESP32 \& MAX30102};
\node[box, fill=yellow!10] (software) at (7,0) {Telemetry\\Python Serial};
\node[box, fill=purple!10] (vr) at (10.5,0) {Unity VR\\(Biofeedback)};

\draw[arrow] (patient) -- node[above, font=\scriptsize] {Optical PPG} (hardware);
\draw[arrow] (hardware) -- node[above, font=\scriptsize] {UART JSON} (software);
\draw[arrow] (software) -- node[above, font=\scriptsize] {WebSocket} (vr);
\draw[arrow, dashed, bend left=25, red] (vr.south) to node[below, font=\scriptsize] {Biofeedback loop aids down-regulation} (patient.south);

\end{tikzpicture}
\caption{System Architecture: ECE \& CSE Integration}
\end{figure}

\end{document}
```
