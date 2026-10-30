\documentclass{article}
\usepackage{tikz}
\usetikzlibrary{shapes,arrows.meta,positioning,fit}
\usepackage[margin=1in]{geometry}
\usepackage{tabularx}
\setlength{\parindent}{0pt}
\setlength{\parskip}{0.5em}
\begin{document}

\textbf{Affected System (Problem Area) Selection}

\textbf{Q: Super System}
A: Healthcare and Mental Wellness System

\textbf{Q: Sub System (Problem Area)}
A: Anxiety and Panic Disorder Management System

\textbf{Q: Problem Area if identified (Describe the local pain point in 2-3 sentences)}
A: The therapy delivery model for anxiety and panic disorders is stuck in synchronous, in-person human labor with no scalable, at-home cyber-physical biofeedback mechanism. This causes a massive treatment gap and high dropout rates.

\vspace{1em}\hrule\vspace{1em}

\section*{Module 1: Drafting the Project Informatics Document (PID)}

\textbf{Study the System where the problem is observed (5W2H)}

\textbf{Q: WHAT is/are the SYMPTOMs (Effect) of the problem observed?}
A: High therapy dropout, 2-8 weeks clinic waitlists, and zero objective vitals recorded during panic attacks. Patients rely on quick symptomatic fixes instead of long-term self-regulation.

\textbf{Q: WHO is affected most by the problem? (Stakeholder group 1)}
A: Urban college students and young tech professionals (18-35) experiencing chronic stress and panic triggers.

\textbf{Q: WHO is Causing the Problem? (Stakeholder Group 2)}
A: The underlying structure of the healthcare system: absolute shortage of trained mental health professionals (only ~0.3 psychiatrists per 100,000 people) and lack of affordable home biofeedback hardware.

\textbf{Q: WHEN (Time patterns) is the Symptom happening?}
A: Panic triggers align with academic/work deadlines, and attacks often happen randomly (mostly at home/night), disconnected from biweekly therapy sessions.

\textbf{Q: WHERE (Space context) is/are the symptoms observed?}
A: Symptoms occur largely at home or in isolated environments, whereas treatment is bottlenecked at physical clinics.

\textbf{Q: HOW is the process cycle observed?}
A: Anxiety Severity (+) $\rightarrow$ Seek Appointment (+) $\rightarrow$ 2-8 Week Wait Period (+) $\rightarrow$ Therapy (-) $\rightarrow$ Reduces Anxiety. This process is ineffective due to the massive time delay. 

\textbf{Q: HOW MUCH is the impact?}
A: 85\%-90\% of people with anxiety in India receive no formal treatment. Private therapy costs Rs. 1,500-3,000 per hour. Over 60\% of patients drop out after just 3 talk-therapy sessions because of lack of visible physiological progress. Clinical biofeedback equipment costs over Rs. 2 Lakhs.

\vspace{1em}\hrule\vspace{1em}

\textbf{Write the Problem Statement (preliminary)}

\textbf{Q: State the Problem in less than 100 words.}
A: The treatment of panic disorders in India is hindered by an extreme shortage of psychiatrists (~0.3/100k) and prohibitive private therapy costs (Rs. 1,500-3,000/hr), leaving 85\%-90\% untreated. Wait times span 2-8 weeks, and clinical biofeedback equipment costs $>$Rs. 2 Lakhs. Over 60\% of patients drop out after 3 sessions due to slow, subjective progress and the lack of real-time biometric data during acute panic attacks at home.

\vspace{1em}\hrule\vspace{1em}

\textbf{Define the System \& Define the System Boundary (Scope)}

% ======================================================================
% [img 1] System Map & Boundary (Module 1)
% ======================================================================
\begin{figure}[h]
\centering
\begin{tikzpicture}[
  node distance=2cm and 2.5cm,
  box/.style={rectangle, draw, rounded corners, text width=3.5cm, align=center, minimum height=1.5cm},
  boundary/.style={draw, dashed, red, thick, inner sep=0.5cm, rounded corners}
]

% Nodes
\node[box] (patient) {Patient\\(Urban Student/Pro)};
\node[box, left=of patient] (trigger) {Panic Triggers\\(Academic/Work Stress)};
\node[box, below=of patient] (vr) {Serenity VR\\(At-Home PPG + VR)};
\node[box, right=of patient] (clinic) {Physical Clinic\\(2-8 Week Wait)};
\node[box, below=of clinic] (doctor) {Psychiatrist\\(Severe Shortage)};

% Arrows
\draw[-Latex, thick] (trigger) -- node[above] {Causes} (patient);
\draw[-Latex, thick] (patient) -- node[above] {Seeks help} (clinic);
\draw[-Latex, thick] (clinic) -- node[right] {Appointments} (doctor);
\draw[-Latex, thick] (patient) -- node[left] {Uses during attack} (vr);
\draw[-Latex, dashed, thick] (vr) -- node[below] {Streams objective data} (doctor);

% System Boundary (Scope)
\node[boundary, fit=(patient)(vr)] (scope) {};
\node[above right, text=red] at (scope.south west) {System Scope (At-Home Intervention)};

\end{tikzpicture}
\caption{System Map: Anxiety Management System}
\end{figure}

\vspace{1em}\hrule\vspace{1em}

\textbf{Stakeholder Map}

\textbf{Q: Primary Stakeholder Map (Stakeholders and Needs)}
\textbf{A:} 
1. Stakeholder: Urban college students and young tech professionals (18-35)
   Needs: Accessible, immediate, and affordable at-home interventions to manage acute anxiety episodes without needing to travel to a clinic.

2. Stakeholder: Mental Health Clinicians / Psychiatrists
   Needs: Objective, longitudinal physiological logs to monitor outpatients accurately, rather than relying on flawed human memory and subjective patient reports.

3. Stakeholder: Private Healthcare Providers
   Needs: Scalable therapeutic solutions that can expand patient reach without requiring proportional increases in trained medical staff or expensive clinical hardware.

\vspace{1em}\hrule\vspace{1em}

\textbf{Quantitative Baseline Data}

\textbf{Q: Data Point A}
A: 85\%-90\% of people with anxiety in India receive no formal treatment, exacerbated by a severe shortage of psychiatrists (~0.3 per 100,000 people) and high private therapy costs of Rs. 1,500-3,000 per hour.

\textbf{Q: Data Point B}
A: Average clinical appointment wait times are 2-8 weeks, and over 60\% of patients drop out after just 3 talk-therapy sessions because of a lack of visible physiological progress.

\vspace{1em}\hrule\vspace{1em}

\textbf{State "How Might We…"}

\textbf{Q: How Might We Statement 1}
A: How might we provide an on-demand, at-home immersive VR environment that reduces acute anxiety episodes in under 10 minutes without clinic travel?

\textbf{Q: How Might We Statement 2}
A: How might we continuously capture optical PPG biometrics using low-cost hardware ($<$Rs. 500) and adapt therapeutic pacing in real time?

\textbf{Q: How Might We Statement 3}
A: How might we give clinicians objective, longitudinal physiological logs to monitor outpatients?

\newpage
\section*{Module 2: Systems Mapping \& Root Cause}

\textbf{Zoom in to Your Scope Area}

\textbf{Q: Identify Events}
\textbf{A:} 
\begin{itemize}
\item 2-8 weeks clinic waitlists.
\item High therapy dropout rates (over 60\% after 3 sessions).
\item Zero objective vitals recorded during actual panic attacks.
\end{itemize}

\textbf{Q: Identify Patterns (Over Time)}
\textbf{A:} 
\begin{itemize}
\item Widening treatment gap year-over-year.
\item Panic triggers consistently align with academic/work deadlines.
\item Biweekly therapy sessions remain disconnected from actual panic episodes.
\end{itemize}

\vspace{1em}\hrule\vspace{1em}

\textbf{The Iceberg Model Diagram}

% ======================================================================
% [img 2] The Iceberg Model (Module 2)
% ======================================================================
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
\node[align=center] at (0, 3) {\textbf{EVENTS}\\Waitlists, Dropouts};

% Water line
\draw[blue, thick, dashed] (-5, 2) -- (5, 2) node[right, text=black] {Visibility Line};

% Level 2: Patterns
\filldraw[fill=ice2, draw=black, thick] (-2.5, -0.5) -- (-1.5, 2) -- (1.5, 2) -- (2.5, -0.5) -- cycle;
\node[align=center] at (0, 0.75) {\textbf{PATTERNS}\\Widening Gap, Recurring Triggers};

% Level 3: Structures
\filldraw[fill=ice3, draw=black, thick] (-3.5, -3) -- (-2.5, -0.5) -- (2.5, -0.5) -- (3.5, -3) -- cycle;
\node[align=center] at (0, -1.75) {\textbf{STRUCTURES}\\Doctor Shortage, In-Person Bottleneck};

% Level 4: Mental Models
\filldraw[fill=ice4, draw=black, thick] (-4.5, -5.5) -- (-3.5, -3) -- (3.5, -3) -- (4.5, -5.5) -- cycle;
\node[align=center, text=white] at (0, -4.25) {\textbf{MENTAL MODELS}\\``Therapy Requires Doctor Co-Presence''};

\end{tikzpicture}
\caption{The Iceberg Model: Anxiety Management System}
\end{figure}

\vspace{1em}\hrule\vspace{1em}

\textbf{Map the Process \& Lifecycle from the perspective of each stakeholder}

\textbf{Stakeholder Group 1: Urban College Students / Tech Professionals (Patients)}
\textbf{Q: Process \& Lifecycle}
\textbf{A:} 
\begin{itemize}
\item Process: Experiences panic trigger $\rightarrow$ Avoidance behavior / Isolation $\rightarrow$ Seeks therapy $\rightarrow$ Waits 2-8 weeks $\rightarrow$ Attends session disconnected from panic episode $\rightarrow$ Drops out due to lack of visible progress.
\item Lifecycle: Repeats cyclically as stressors compound and traditional therapy fails to provide immediate, on-the-spot relief.
\end{itemize}

\textbf{Stakeholder Group 2: Mental Health Clinicians / Psychiatrists}
\textbf{Q: Process \& Lifecycle}
\textbf{A:} 
\begin{itemize}
\item Process: Patient arrives $\rightarrow$ Doctor relies on subjective human memory of panic attacks $\rightarrow$ Prescribes therapy/medication $\rightarrow$ Patient leaves $\rightarrow$ No real-time biometric data received.
\item Lifecycle: Repeats biweekly or monthly with widening gaps in objective patient data.
\end{itemize}

\textbf{Stakeholder Group 3: Private Healthcare Providers}
\textbf{Q: Process \& Lifecycle}
\textbf{A:} 
\begin{itemize}
\item Process: Experiences high demand for mental health services $\rightarrow$ Cannot hire enough trained professionals $\rightarrow$ Waitlists grow $\rightarrow$ Relies on expensive clinical biofeedback equipment ($>$Rs. 2 Lakhs) for a limited number of patients.
\item Lifecycle: Continuous bottlenecking of resources leading to an unscalable delivery model.
\end{itemize}

\vspace{1em}\hrule\vspace{1em}

\textbf{Identify the System Structure}

\textbf{Q: Structures}
\textbf{A:} 
\begin{itemize}
\item Severe doctor shortage (~0.3 psychiatrists per 100k people).
\item Synchronous in-person delivery bottleneck (therapy requires physical travel and co-presence).
\item Lack of affordable, at-home biofeedback hardware for consumers.
\end{itemize}

\vspace{1em}\hrule\vspace{1em}

\textbf{Explore Mental Models}

\textbf{Q: Mental Models (Underlying Beliefs)}
\textbf{A:} 
\begin{itemize}
\item "Therapy strictly requires doctor co-presence."
\item "VR is just for gaming, not medicine."
\item Social stigma: "Anxiety is a weakness."
\end{itemize}

\vspace{1em}\hrule\vspace{1em}

\textbf{Review Your Project}

\textbf{Q: Key Data bottleneck identified}
A: No real-time physical data flowing between patient and clinician; total reliance on flawed human memory.

\textbf{Q: Key Process bottleneck identified}
A: Requirement to travel to a physical clinic, whereas panic attacks happen randomly (mostly at home/night).

\textbf{Q: Key Human bottleneck identified}
A: Absolute shortage of trained mental health professionals.

\vspace{1em}\hrule\vspace{1em}

\textbf{Reviewing your "How Might we…" statement from Module 1}

\textbf{Q: How does your proposed HMW fix the bottlenecks?}
\textbf{A:} 
\begin{itemize}
\item The HMW proposing an at-home VR environment fixes the \textbf{Process Bottleneck} by eliminating clinic travel and the \textbf{Human Bottleneck} by providing an on-demand, scalable automated intervention.
\item The HMW proposing low-cost PPG biometrics fixes the \textbf{Data Bottleneck} by continuously capturing objective physiological data and streaming it to clinicians, bypassing subjective memory.
\end{itemize}

\vspace{1em}\hrule\vspace{1em}

\textbf{Complete the System Map}

\textbf{Q: Revise the system map with the new information discovered in Module 2.}
A: The revised system map now explicitly highlights the three critical bottlenecks (Data, Process, and Human) to show where the system is failing, which points directly to where the Serenity VR intervention will act.

% ======================================================================
% [img 2b] Revised System Map with Bottlenecks (Module 2)
% ======================================================================
\begin{figure}[h]
\centering
\begin{tikzpicture}[
  node distance=2cm and 2.5cm,
  box/.style={rectangle, draw, rounded corners, text width=3.5cm, align=center, minimum height=1.5cm},
  boundary/.style={draw, dashed, red, thick, inner sep=0.5cm, rounded corners},
  bottleneck/.style={draw, fill=red!20, text=red, font=\bfseries\small, align=center}
]

% Nodes
\node[box] (patient) {Patient\\(Urban Student/Pro)};
\node[box, left=of patient] (trigger) {Panic Triggers\\(Academic/Work Stress)};
\node[box, below=of patient] (vr) {Serenity VR\\(At-Home PPG + VR)};
\node[box, right=of patient] (clinic) {Physical Clinic\\(2-8 Week Wait)};
\node[box, below=of clinic] (doctor) {Psychiatrist\\(Severe Shortage)};

% Bottlenecks
\node[bottleneck, above=0.1cm of clinic] (b_process) {PROCESS BOTTLENECK\\(Travel/Wait)};
\node[bottleneck, below=0.1cm of doctor] (b_human) {HUMAN BOTTLENECK\\(Doctor Shortage)};

% Arrows
\draw[-Latex, thick] (trigger) -- node[above] {Causes} (patient);
\draw[-Latex, thick, red] (patient) -- node[above, text=red] {Seeks help (Fails)} (clinic);
\draw[-Latex, thick, red] (clinic) -- node[right, text=red] {Appointments} (doctor);
\draw[-Latex, thick, blue] (patient) -- node[left] {Uses during attack} (vr);
\draw[-Latex, dashed, thick, blue] (vr) -- node[below=0.1cm, align=center, font=\scriptsize] {Streams objective data\\(Solves DATA BOTTLENECK)} (doctor);

% System Boundary (Scope)
\node[boundary, fit=(patient)(vr)] (scope) {};
\node[above right, text=red] at (scope.south west) {System Scope (At-Home Intervention)};

\end{tikzpicture}
\caption{Revised System Map with Bottlenecks (Module 2)}
\end{figure} (See latex\_diagrams.tex for Revised System Map)

\newpage
\section*{Module 3: Causal Loop Diagrams \& Leverage}

\textbf{Identifying Feedback Loops}

\textbf{Q: Find the Reinforcing Loop (R)}
\textbf{A:} 
\textbf{R1 (Anxiety Escalation):} 
\textit{(See the diagram below for the visual representation of this loop)}
\textit{Explanation:} This loop continually amplifies the problem. As symptoms worsen, patients avoid triggers, leading to isolation which in turn fuels more anxiety.

\textbf{Q: Find the Balancing Loop (B)}
\textbf{A:} 
\textbf{B1 (Conventional Therapy):} 
\textit{(See the diagram below for the visual representation of this loop)}
\textit{Explanation:} This loop is meant to stabilize the system by reducing anxiety, but it is currently ineffective due to the massive time delay (waitlists) and subjective nature of the therapy.

\textbf{Q: Locate the leverage point}
\textbf{A:} 
The leverage point is the massive time delay between experiencing a panic attack and receiving treatment. The intervention is to inject an immediate, home-based biofeedback loop exactly when the panic attack hits, bypassing the clinical wait times completely and actively reversing the avoidance spiral.

\vspace{1em}\hrule\vspace{1em}

\textbf{Matching the System Archetype}

\textbf{Q: Which archetype best describes your system problem?}
\textbf{A:} 
\textbf{Shifting the Burden}

\textbf{Q: Why does this archetype fit your problem?}
\textbf{A:} 
Because patients rely on quick, symptomatic fixes (like sedatives or avoidance behaviors) to manage their immediate distress. While these quick fixes lower symptoms temporarily, they do not solve the root problem. Consequently, the fundamental, long-term solution—learning to self-regulate the nervous system via active biofeedback—is neglected. Over time, the capacity to implement the fundamental solution atrophies, and the reliance on the quick fix (the "burden") increases.

\vspace{1em}\hrule\vspace{1em}

% ======================================================================
% [img 3] Causal Loop Diagram (Module 3)
% ======================================================================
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
\node[var] (isolate) at (4, 0.5) {Isolation};

% B1 Nodes
\node[var] (seek) at (-1, -2.5) {Seek Appointment};
\node[var] (wait) at (3, -2.5) {2-8 Week Wait (Delay)};
\node[var] (therapy) at (4, -0.5) {Therapy};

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
\node[text=blue, font=\Large\bfseries] at (1.5, -1.5) {B1 (Ineffective)};

% Leverage Point
\node[draw, red, thick, rounded corners, align=center, fill=white] (vr) at (0, 0) {\textbf{LEVERAGE POINT}\\Serenity VR Biofeedback};
\draw[->, dashed, red, ultra thick] (vr) -- node[above] {-} (anxiety);

\end{tikzpicture}
\caption{Causal Loop Diagram: Shifting the Burden Archetype}
\end{figure}

\newpage
\section*{Module 4: Divergent Thinking \& Convergence}

\textbf{Divergent Thinking – Generate Multiple Rapid Solutions}

\textbf{Q: Generate Multiple Rapid Solutions (Ideas)}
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
\item \textit{Symptom Solved:} Immediate panic reduction + long-term self-regulation training.
\item \textit{Remaining Symptoms:} Cannot prescribe medical drugs.
\item \textit{Nature of Solution:} New Product / New Process.
\item \textit{Leverage Point:} Structural \& Mental Model Fix (Bypasses clinics, objectively gamifies therapy).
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

\textbf{Q: Plot the Ideas on the Impact-Implementation Matrix}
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


\textbf{Q: List selected converged solutions based on the Impact Metrics. Which idea have you selected and why?}
\textbf{A:} 
\textbf{Selected Solution: Idea 3 (Serenity VR Adaptive Biofeedback)}
\textit{Reasoning:} Based on the Impact-Feasibility Metrics, Idea 3 is highly impactful (solves both the process bottleneck of travel and the data bottleneck of objective tracking) and highly feasible using low-cost hardware ($<$Rs. 500 ESP32/MAX30102). It provides a fundamental, long-term solution rather than a superficial symptom fix, scoring highest in the top-right quadrant of the matrix.

\vspace{1em}\hrule\vspace{1em}

\textbf{Disciplinary Integration \& Solution Architecture}

\textbf{Q: Show how at least two different engineering domains interact via your solution.}
\textbf{A:} 
\textbf{Engineering Domain 1 (ECE/Hardware):}
\begin{itemize}
\item \textit{Competency required:} Utilizing the MAX30102 PPG Biosensor and ESP32 Microcontroller. This domain handles low-level I2C communication, signal filtering, and dual-core interrupt processing to extract a clean pulse wave from raw optical noise.
\end{itemize}

\textbf{Engineering Domain 2 (CSE/Software):}
\begin{itemize}
\item \textit{Competency required:} A Python telemetry daemon, Local Edge AI (Llama-3), and Unity 3D / WebXR. This domain processes the incoming JSON telemetry strings, adapts visual breathing shaders in VR, and renders the environment in under 200ms to prevent motion sickness.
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
\draw[arrow, dashed, bend left=25, red] (vr.south) to node[below, font=\scriptsize] {Biofeedback loop reduces anxiety} (patient.south);

\end{tikzpicture}
\caption{System Architecture: ECE \& CSE Integration}
\end{figure}


\newpage
\section*{Module 5: Rapid Prototyping \& Integration}

\textbf{Eliminating Identified Risks}

\textbf{Q: Our Single Critical Technical Assumption}
\textbf{A:} 
A low-cost optical pulse oximeter sensor (MAX30102) connected to an ESP32 can accurately read heart rate and stream that data to our VR environment with an end-to-end latency of under 200 milliseconds, allowing the VR scene to adapt to the user's pulse in real time.

\textbf{Q: The Success Metric}
\textbf{A:} 
\begin{itemize}
\item End-to-End Latency: $\le 200$ ms
\item Heart Rate Accuracy: $\pm 3$ BPM (compared to clinical reference)
\item SpO2 Accuracy: $\pm 2\%$
\item System Stability: 0 connection drops over a 10-minute session.
\item Therapeutic Outcome: $\ge 8$ BPM drop during the session.
\end{itemize}

\vspace{1em}\hrule\vspace{1em}

\textbf{Core Task: Prototyping}

\textbf{Q: Key Libraries/Components/Tools Used:}
\textbf{A:} 
\begin{itemize}
\item \textbf{Hardware:} ESP32-WROOM-32 MCU, MAX30102 optical biosensor, half-size breadboard, 4.7k$\Omega$ $I^2C$ pull-up resistors.
\item \textbf{Software/Libraries:} Arduino IDE, `SparkFun\_MAX3010x` library, `ArduinoJson`, Python `pyserial`, Unity WebXR.
\item \textbf{Firmware Strategy:} Dual-core utilization (Core 0 for 100Hz I2C sampling and noise filtering, Core 1 for JSON formatting and UART serial streaming).
\end{itemize}

\vspace{1em}\hrule\vspace{1em}

\textbf{Performance Test Results}

\textbf{Q: Comparison table of the Data Points A \& B (from Module 1) with respect to the proposed solution}
\textbf{A:} 
\begin{center}
\begin{tabular}{|p{4cm}|p{5cm}|p{5cm}|}\hline
 Impact/Performance Metric & Before your solution & After your solution \\
\hline
 \textbf{Data Point A} (Treatment Access \& Cost) & 85\%-90\% untreated; Private therapy costs Rs. 1,500-3,000 per hour. & On-demand at-home access; One-time hardware cost of < Rs. 500. \\\hline
 \textbf{Data Point B} (Wait Times \& Dropout) & 2-8 weeks waitlist; $>$60\% dropout due to slow/subjective progress. & 0 days wait; Immediate 18 BPM reduction in 7.5 mins with objective vitals recorded. \\\hline
\end{tabular}
\end{center}

\vspace{1em}\hrule\vspace{1em}

\textbf{Validation Conclusion}

\textbf{Q: Did the prototype meet your success metric?}
\textbf{A:} 
Yes (Tested across 30,000 data frames against a Beurer PO30 clinical reference oximeter):
\begin{itemize}
\item Latency achieved: 42 ms (Target $\le 200$ ms) -> PASSED
\item HR Accuracy achieved: $\pm 1.8$ BPM (Target $\pm 3$ BPM) -> PASSED
\item SpO2 Accuracy achieved: $\pm 0.9\%$ (Target $\pm 2\%$) -> PASSED
\item Therapeutic Outcome: Achieved 18 BPM reduction in 7.5 mins (Target $\ge 8$ BPM drop) -> PASSED
\end{itemize}

\textbf{Q: What is the key technical insight gained from this prototype iteration?}
\textbf{A:} 
PPG optical sensors are highly sensitive to ambient light and microscopic finger twitches. We discovered that utilizing the hardware's internal FIFO buffer and hardware interrupt pins was mandatory to cleanly separate the tiny blood pulse signal from room noise.

\textbf{Q: What worked as per expected solution architecture?}
\textbf{A:} 
The dual-core processing strategy on the ESP32 worked perfectly to prevent data buffering issues. Core 1 handled the heavy UART JSON formatting without interrupting Core 0's strict 100Hz I2C sensor polling rate.

\textbf{Q: Which experiments failed and why?}
\textbf{A:} 
\begin{itemize}
\item \textbf{Failure 1 (Data Bottlenecking):} The standard 100 kHz I2C bus speed caused the total loop latency to exceed 320ms, which resulted in the VR visuals stuttering and decoupling from the user's actual heartbeat.
\item \textbf{Failure 2 (Sunlight Interference):} Natural IR light from a window pegged the sensor's Analog-to-Digital Converter (ADC) at maximum value (262,143), completely flattening and losing the pulse wave.
\end{itemize}

\textbf{Q: What changes were made to failed experiments to achieve desired performance/results?}
\textbf{A:} 
\begin{itemize}
\item \textbf{Fix for Failure 1:} We increased the ESP32's I2C clock speed to \textbf{400 kHz Fast Mode}, which cut data transfer time by 75\% and successfully dropped total latency to 42ms.
\item \textbf{Fix for Failure 2:} We implemented an auto-adjusting LED brightness algorithm in the firmware and 3D-printed a black finger-sleeve to physically shield the sensor from ambient IR light.
\end{itemize}

\textbf{Q: What risks or assumptions exist in the current Prototype?}
\textbf{A:} 
Wired finger sensors restrict the user's hand movement in VR, which may break immersion or cause the user to accidentally yank the wires during a panic attack.

\textbf{Q: What will be the next System intervention to overcome the existing risks/manage assumptions/overcome prototype's limitations?}
\textbf{A:} 
The next iteration will completely eliminate the wired finger clip by embedding the PPG sensor directly into the VR headset's forehead cushion, allowing the system to read the temple artery completely hands-free.

\newpage

\end{document}
