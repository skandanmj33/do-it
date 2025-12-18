# Project Pseudocode: AI Fitness Trainer

This document outlines the core logic of the AI Fitness Trainer application in pseudocode format.

## 1. Main System Loop (Frontend)

This loop runs continuously in the browser to capture video, detect poses, and update the UI.

```pseudocode
CLASS AIFitnessTrainer:
    INITIALIZE:
        Load MediaPipe Pose model
        Setup Camera
        Initialize UI elements (Canvas, Stats, Feedback)
        Set current_exercise = "Squats"
        Set frame_count = 0

    FUNCTION StartSession():
        Request Camera Access
        IF access granted:
            Start Video Stream
            Start PoseDetectionLoop()
        ELSE:
            Show Error Message

    FUNCTION PoseDetectionLoop():
        WHILE session_is_active:
            Capture current video frame
            Detect Pose Landmarks using MediaPipe(frame)
            
            IF landmarks detected:
                Draw skeleton on Canvas
                
                # Throttle API calls to every 3rd frame for performance
                IF frame_count % 3 == 0:
                    Send landmarks to Backend API (analyze_pose)
                    Receive response (reps, form_score, feedback, phase)
                    
                    UpdateUI(reps, form_score, phase)
                    DisplayFeedback(feedback)
                    
                    IF VoiceFeedbackEnabled:
                        Speak(feedback)
            
            frame_count = frame_count + 1
            Wait for next animation frame

    FUNCTION StopSession():
        Stop Video Stream
        Send SaveWorkoutRequest to Backend
        Show Session Summary
```

## 2. Exercise Analysis Algorithm (Backend)

This logic runs on the server for every batch of landmarks received.

```pseudocode
CLASS ExerciseAnalyzer:
    CONSTANTS:
        SQUAT_ANGLES = [Hip, Knee, Ankle]
        PUSHUP_ANGLES = [Shoulder, Elbow, Wrist]
        THRESHOLDS = {
            'squats': {min: 70, max: 160},
            'pushups': {min: 90, max: 160}
        }

    FUNCTION AnalyzePose(landmarks, exercise_type):
        # 1. Calculate Joint Angles
        IF exercise_type == "Squats":
            angle = CalculateAngle(Hip, Knee, Ankle)
        ELSE IF exercise_type == "Pushups":
            angle = CalculateAngle(Shoulder, Elbow, Wrist)
        
        # 2. Detect Movement Phase
        current_phase = DetectPhase(angle, exercise_type)
        
        # 3. Count Repetitions
        rep_completed = ProcessRepetition(current_phase)
        
        # 4. Evaluate Form
        form_data = EvaluateForm(landmarks, angle, exercise_type)
        
        RETURN {
            reps: total_reps,
            phase: current_phase,
            form_score: form_data.score,
            feedback: form_data.messages
        }

    FUNCTION CalculateAngle(Point A, Point B, Point C):
        Vector BA = A - B
        Vector BC = C - B
        DotProduct = Dot(BA, BC)
        Magnitude = Length(BA) * Length(BC)
        Angle = arccos(DotProduct / Magnitude) * (180 / PI)
        RETURN Angle
```

## 3. Phase Detection & Rep Counting Logic

The system uses a State Machine to track the user's movement and count valid repetitions.

```pseudocode
FUNCTION DetectPhase(angle, exercise_config):
    IF angle <= exercise_config.min_angle:
        RETURN "Bottom"  # Deepest point of exercise
    ELSE IF angle >= exercise_config.max_angle:
        RETURN "Standing" # Starting/Ending position
    ELSE:
        RETURN "Transition"

FUNCTION ProcessRepetition(current_phase):
    # Confirm phase stability (must stay in phase for N frames)
    IF current_phase == last_phase:
        frames_in_phase++
    ELSE:
        frames_in_phase = 0
        last_phase = current_phase

    IF frames_in_phase > CONFIRMATION_THRESHOLD:
        AddToPhaseHistory(current_phase)

    # Check for valid repetition pattern
    # Pattern: Standing -> Bottom -> Standing
    IF PhaseHistory matches [Standing, Bottom, Standing]:
        IF TimeSinceLastRep > MIN_REP_TIME:
            Increment RepCount
            Reset PhaseHistory
            RETURN True
            
    RETURN False
```

## 4. Form Scoring Logic

Calculates a percentage score based on biomechanical deviations.

```pseudocode
FUNCTION EvaluateForm(landmarks, main_angle, exercise_type):
    score = 100
    feedback_list = []

    IF exercise_type == "Squats":
        # Check Depth
        IF main_angle > 120 (Too shallow):
            score = score - 15
            AddFeedback("Go deeper")
        
        # Check Knee Stability (Valgus)
        knee_distance = Distance(LeftKnee, RightKnee)
        ankle_distance = Distance(LeftAnkle, RightAnkle)
        IF knee_distance < ankle_distance * 0.8:
            score = score - 10
            AddFeedback("Keep knees out")

    IF exercise_type == "Pushups":
        # Check Elbow Flare
        elbow_angle = CalculateAngle(Shoulder, Elbow, Wrist)
        IF elbow_angle > 150 (Not low enough):
            score = score - 12
            AddFeedback("Lower chest more")

    # Smoothness Penalty
    velocity = CalculateVelocity(landmarks)
    IF velocity is unstable:
        score = score - 5
        AddFeedback("Control your movement")

    RETURN {
        score: Max(0, score),
        messages: feedback_list
    }
```
