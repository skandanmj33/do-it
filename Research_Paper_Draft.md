# Research Paper Sections: AI Fitness Trainer

Based on the analysis of the "AI Fitness Trainer" project and the structure of the provided reference paper, here are the drafted sections for **Methodology**, **System Design**, and **Algorithms**.

---

## IV. METHODOLOGY

The methodology adopted for the development of the AI Fitness Trainer focuses on creating a real-time, non-intrusive, and accessible system for exercise monitoring. The process involves several key stages:

### 1. Requirements Analysis and Technology Selection
The primary goal was to develop a system capable of running on standard consumer hardware (laptops/smartphones) without specialized sensors.
*   **Computer Vision**: Google MediaPipe Pose was selected for its high-fidelity landmark detection and cross-platform optimization.
*   **Backend Framework**: Python Flask was chosen for its flexibility in handling API requests and integrating with scientific computing libraries (NumPy).
*   **Frontend**: A web-based approach (HTML5/JavaScript) was adopted to ensure zero-installation accessibility.

### 2. Data Acquisition
The system utilizes the user's device camera to capture a live video stream. Unlike traditional depth-sensor-based systems (e.g., Kinect), this approach relies solely on 2D RGB data. The video feed is processed frame-by-frame to ensure real-time performance.

### 3. Pose Estimation and Feature Extraction
For each video frame, the MediaPipe Pose model detects 33 3D skeletal landmarks. From these landmarks, the system extracts critical geometric features, specifically joint angles (e.g., knee angle for squats, elbow angle for pushups) and limb vectors. These features serve as the raw input for the exercise analysis algorithms.

### 4. Exercise Logic and State Management
A custom state machine was developed to model human movement. Instead of simple thresholding, the system tracks the user's movement through distinct phases (e.g., eccentric, concentric, isometric). This ensures that repetitions are only counted when a full, valid movement cycle is completed.

### 5. Real-Time Feedback Loop
The system implements a closed-loop feedback mechanism. As the user performs an exercise, the analyzed metrics are compared against biomechanical ideals. Deviations (e.g., "knees caving in") trigger immediate visual and audio feedback, allowing the user to correct their form instantly.

---

## V. SYSTEM DESIGN

The system follows a modular Client-Server architecture designed for scalability and maintainability.

### 1. System Architecture
*   **Client-Side (Frontend)**:
    *   **Capture Module**: Accesses the webcam via the WebRTC API.
    *   **Rendering Module**: Draws the skeletal overlay and feedback indicators on an HTML5 Canvas.
    *   **Interaction Layer**: Handles user inputs (exercise selection, voice toggle) and displays real-time statistics (reps, form score).
*   **Server-Side (Backend)**:
    *   **API Layer**: RESTful endpoints (Flask) manage session state, user authentication, and data persistence.
    *   **Analysis Engine**: The core computational unit (`EnhancedExerciseAnalyzer`) that processes landmark data to compute angles, detect phases, and evaluate form.
    *   **Data Layer**: SQLite database stores user profiles and detailed workout history.

### 2. Data Flow
1.  **Input**: Video frames are captured by the browser.
2.  **Preprocessing**: Key landmark coordinates are extracted and sent to the backend via JSON payloads.
3.  **Processing**: The backend calculates joint angles, updates the exercise state machine, and generates feedback.
4.  **Storage**: Upon session completion, aggregate data (total reps, average accuracy, calories) is committed to the database.
5.  **Output**: Processed results are returned to the client for visualization and audio synthesis.

### 3. AI Integration
*   **Pose Detection**: Utilizes a pre-trained Convolutional Neural Network (CNN) from MediaPipe.
*   **Generative AI**: Integration with Google Gemini API allows the system to generate personalized, natural language workout reports and actionable insights based on historical performance data.

---

## VI. ALGORITHMS

The core intelligence of the system relies on geometric algorithms and state-based logic.

### 1. Joint Angle Calculation
To analyze form, the system calculates the angle $\theta$ at a joint (e.g., knee) formed by three key points $A, B, C$ (e.g., hip, knee, ankle). The angle is derived using the dot product of vectors $\vec{BA}$ and $\vec{BC}$:

$$
\theta = \arccos\left(\frac{\vec{BA} \cdot \vec{BC}}{|\vec{BA}| |\vec{BC}|}\right) \times \frac{180}{\pi}
$$

This calculation is performed for all relevant joints for the selected exercise (e.g., both knees for squats, both elbows for pushups).

### 2. Phase Detection State Machine
The system employs a finite state machine (FSM) to track exercise progress.
*   **States**: `Neutral` $\rightarrow$ `Transition` $\rightarrow$ `Bottom` (Point of maximum inflection) $\rightarrow$ `Transition` $\rightarrow$ `Standing` (Return to start).
*   **Logic**: Transitions are triggered when the key joint angle crosses specific thresholds (e.g., $< 90^\circ$ for squat depth) and remains stable for a buffer period (smoothing).

### 3. Repetition Counting Algorithm
A repetition is incremented only when the state machine completes a valid cycle:
1.  Start in `Standing` state.
2.  Pass through `Bottom` state (confirming depth).
3.  Return to `Standing` state.
4.  **Pattern Matching**: The sequence of detected phases is compared against a canonical pattern (e.g., `['standing', 'bottom', 'standing']`) to filter out noise and partial reps.

### 4. Form Scoring and Movement Quality
The "Form Score" ($S$) is a dynamic value starting at 100%, penalized by detected errors:
$$
S_{final} = 100 - \sum (w_i \times E_i)
$$
Where $E_i$ is a detected error (e.g., "knees inward") and $w_i$ is the penalty weight.
Additionally, **Movement Quality** is assessed by analyzing the variance in limb velocity (smoothness) and position (stability) over a sliding window of frames.
