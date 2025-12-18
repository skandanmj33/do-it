# System Design & Architecture: AI Fitness Trainer

This document provides a comprehensive technical overview of the AI Fitness Trainer application, including system architecture, data flow, and algorithmic logic.

## 1. High-Level System Architecture

The application follows a **Client-Server** architecture. The client handles real-time video processing and user interaction, while the server manages heavy computational analysis, data persistence, and AI integration.

```mermaid
graph TD
    subgraph Client ["Client Side - Browser"]
        UI["User Interface (HTML/CSS)"]
        Cam["Webcam Input"]
        MP["MediaPipe Pose (JS)"]
        Trainer["Trainer.js Logic"]
        
        Cam --> MP
        MP -->|Landmarks| Trainer
        Trainer -->|"Feedback/Stats"| UI
    end

    subgraph Server ["Server Side - Flask"]
        API["API Endpoints (api.py)"]
        Analyzer["Exercise Analyzer (Python)"]
        Gemini["Gemini AI Integration"]
        Auth["Authentication (auth.py)"]
        
        API --> Analyzer
        API --> Auth
        API --> Gemini
    end

    subgraph Database ["Data Layer"]
        SQLite[("SQLite DB")]
    end

    Trainer <-->|"JSON/REST"| API
    API <-->|SQL| SQLite
```

---

## 2. Data Flow Diagram (DFD)

This diagram illustrates how data moves through the system during a workout session.

```mermaid
sequenceDiagram
    participant User
    participant Browser as "Browser (Client)"
    participant Server as "Flask Server"
    participant DB as Database
    participant AI as "Gemini AI"

    User->>Browser: Opens Workout Page
    Browser->>Server: Request Page
    Server-->>Browser: Return HTML/JS/CSS
    
    User->>Browser: Starts Camera
    Browser->>Browser: Capture Video Frame
    Browser->>Browser: MediaPipe Detects Landmarks
    
    loop Every 3 Frames (Throttled)
        Browser->>Server: POST /api/analyze_pose (Landmarks)
        Server->>Server: Calculate Angles & Phase
        Server->>Server: Check Form & Count Reps
        Server-->>Browser: Return {reps, feedback, score}
    end
    
    Browser->>User: Display Feedback & Stats
    Browser->>User: Voice Feedback (TTS)
    
    User->>Browser: Stop Workout
    Browser->>Server: POST /api/save_workout
    Server->>DB: Insert Workout Session
    Server-->>Browser: Confirmation
    
    User->>Browser: Request Report
    Browser->>Server: POST /api/generate_report
    Server->>DB: Fetch History
    Server->>AI: Send History & Prompt
    AI-->>Server: Return Analysis
    Server-->>Browser: Display AI Report
```

---

## 3. User Journey Flowchart

The typical workflow for a user interacting with the application.

```mermaid
flowchart TD
    Start([Start]) --> Login{Logged In?}
    Login -- No --> Auth[Login / Register]
    Auth --> Dashboard
    Login -- Yes --> Dashboard[Home Dashboard]
    
    Dashboard --> Select[Select Exercise]
    Select --> Cam[Start Camera]
    
    Cam --> Workout{Workout Active?}
    Workout -- Yes --> Pose[Pose Detection]
    Pose --> Feedback[Receive AI Feedback]
    Feedback --> Workout
    
    Workout -- Stop --> Save[Save Session]
    Save --> History[View History]
    
    History --> Report[Generate AI Report]
    Report --> End([End])
```

---

## 4. Class Diagram (Simplified)

Key classes and their relationships in the codebase.

```mermaid
classDiagram
    class EnhancedAIFitnessTrainer {
        +startCamera()
        +onPoseResults(results)
        +updateFeedback(message)
        +saveWorkout()
        +deleteWorkout(id)
    }

    class EnhancedExerciseAnalyzer {
        +exercise_configs
        +calculate_joint_angles()
        +detect_exercise_phase()
        +process_repetition_counting()
        +generate_detailed_feedback()
    }

    class User {
        +id
        +username
        +password_hash
    }

    class WorkoutSession {
        +id
        +user_id
        +exercise_name
        +total_reps
        +avg_form_score
    }

    EnhancedAIFitnessTrainer ..> EnhancedExerciseAnalyzer : Sends Data via API
    EnhancedExerciseAnalyzer -- WorkoutSession : Generates Data
    User "1" -- "*" WorkoutSession : Has
```

## 5. Algorithmic Logic

### A. Angle Calculation
The core of the analysis relies on vector geometry.
**Formula**: $\theta = \arccos(\frac{\vec{BA} \cdot \vec{BC}}{|\vec{BA}| |\vec{BC}|})$
Where $B$ is the joint (e.g., knee), and $A, C$ are adjacent points (hip, ankle).

### B. Repetition Counting (State Machine)
A repetition is only counted when the user completes a full cycle:
1.  **Standing**: Key angle > Max Threshold (e.g., 160°)
2.  **Descent**: Angle decreases.
3.  **Bottom**: Key angle < Min Threshold (e.g., 90°)
4.  **Ascent**: Angle increases.
5.  **Standing**: Returns to start.

### C. Form Scoring
*   **Base Score**: 100
*   **Penalties**: Deducted for specific errors (e.g., -15 for shallow squat, -10 for knee valgus).
*   **Smoothing**: Scores are averaged over the session to provide a stable "Avg Form Score".
