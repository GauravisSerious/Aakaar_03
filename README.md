# AAKAR — Technical Documentation

**Autism Assistive Kit for Awareness & Recognition**
**Version:** 1.0.0 | **Last Updated:** April 2026

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [System Architecture](#2-system-architecture)
3. [File System Structure](#3-file-system-structure)
4. [Workflow Explanation](#4-workflow-explanation)
5. [Diagrams](#5-diagrams)
6. [Technical Terms & Definitions](#6-technical-terms--definitions)
7. [Technologies Used](#7-technologies-used)
8. [Best Practices & Design Decisions](#8-best-practices--design-decisions)

---

## 1. Project Overview

### What is Aakar?

**Aakar** (आकार — meaning "shape" or "form" in Hindi) is a cross-platform mobile and desktop application designed to help **children on the autism spectrum** learn to recognize, understand, and express emotions. It serves as a comprehensive **Autism Assistive Kit for Awareness & Recognition**.

### The Problem It Solves

Children with Autism Spectrum Disorder (ASD) often struggle with:
- **Recognizing facial emotions** in others
- **Expressing their own emotions** appropriately
- **Social interaction** and understanding social cues
- **Engagement with learning** through traditional methods

Aakar addresses these challenges by providing an AI-powered, gamified learning platform that makes emotion education interactive, engaging, and measurable.

### Key Features

| Feature | Description |
|---------|-------------|
| 🎭 **AI Emotion Detection** | Detects facial emotions using DeepFace (cloud) or TFLite (on-device) |
| 📡 **Live Emotion Detection** | Real-time face detection via WebView + face-api.js |
| 🎮 **Therapeutic Games** | 15+ educational games (memory, puzzles, mazes, letter tracing, etc.) |
| 👧 **Child Dashboard** | Gamified interface with emotion buddy, mood journal, social stories |
| 👩‍🏫 **Teacher Dashboard** | Student tracking, behavior logs, session notes, report generation |
| 🧑‍⚕️ **Therapist Dashboard** | Client management, emotion analytics, therapy goals, PDF reports |
| 👨‍👩‍👧 **Parent Dashboard** | Child progress monitoring, therapist messages, resources hub |
| 🤖 **AI Chatbot** | Conversational emotion support companion |
| 🌍 **Bilingual** | Full English and Hindi localization |
| 🌙 **Dark/Light Theme** | Premium dark mode with theme-aware components |
| 📊 **Analytics** | Emotion history tracking, progress charts, PDF report export |

### User Roles

```mermaid
graph LR
    A[Aakar App] --> B[👧 Child]
    A --> C[👩‍🏫 Teacher]
    A --> D[🧑‍⚕️ Therapist]
    A --> E[👨‍👩‍👧 Parent]
    A --> F[🔧 Admin]
    
    B --> B1[Games & Activities]
    B --> B2[Emotion Detection]
    B --> B3[Mood Journal]
    
    C --> C1[Student Profiles]
    C --> C2[Session Monitoring]
    C --> C3[Report Generation]
    
    D --> D1[Client Management]
    D --> D2[Emotion Analytics]
    D --> D3[Therapy Goals]
    
    E --> E1[Progress Tracking]
    E --> E2[Messages]
    E --> E3[Resources]
```

---

## 2. System Architecture

Aakar follows a **hybrid architecture** combining on-device computation with an optional cloud backend.

### High-Level Architecture

```mermaid
graph TB
    subgraph Mobile["📱 Flutter Mobile App"]
        UI[UI Layer - Pages & Widgets]
        PROV[State Management - Providers]
        SVC[Service Layer]
        DB[Local Database - SQLite]
        HIVE[Cache - Hive]
    end

    subgraph Backend["🖥️ Python Backend Server"]
        API[FastAPI Server]
        DF[DeepFace Engine]
        HAAR[OpenCV Haar Cascade]
    end

    subgraph Assets["📦 Bundled Assets"]
        TFLITE[TFLite Emotion Model]
        FACEAPI[face-api.js Models]
        L10N[Localization Files]
    end

    UI --> PROV
    PROV --> SVC
    SVC --> DB
    SVC --> HIVE
    SVC -->|HTTP POST /analyze-emotion| API
    API --> HAAR
    HAAR --> DF
    DF -->|JSON Response| SVC

    UI --> TFLITE
    UI --> FACEAPI
    UI --> L10N
```

### Component Interaction

| Layer | Role | Key Files |
|-------|------|-----------|
| **UI Layer** | Screens, navigation, user interaction | `pages/`, `widgets/` |
| **State Management** | Business logic, reactive data | `providers/` (8 providers) |
| **Service Layer** | API calls, ML inference, TTS | `services/` (7 services) |
| **Data Layer** | Persistence, caching | `database/database_helper.dart`, Hive |
| **Backend** | Cloud emotion detection | `backend/main.py` (FastAPI) |

### Three Detection Modes

```mermaid
graph LR
    subgraph Mode1["Mode 1: On-Device TFLite"]
        A1[Camera/Gallery Image] --> B1[FaceDetectorService]
        B1 --> C1["MLService (TFLite)"]
        C1 --> D1[Emotion Result]
    end

    subgraph Mode2["Mode 2: Cloud DeepFace"]
        A2[Camera/Gallery Image] --> B2[DeepFaceService]
        B2 -->|HTTP POST| C2["FastAPI Backend"]
        C2 --> D2[DeepFace + OpenCV]
        D2 --> E2[Emotion Result]
    end

    subgraph Mode3["Mode 3: Live WebView"]
        A3[Front Camera Stream] --> B3["WebView (face-api.js)"]
        B3 --> C3[TinyFaceDetector]
        C3 --> D3[FaceExpressionNet]
        D3 --> E3[Real-time Result]
    end
```

---

## 3. File System Structure

### Root Directory

```
aakar_02-main/
├── 📱 lib/                          # Flutter application source code
├── 🖥️ backend/                      # Python FastAPI backend for DeepFace
├── 📦 assets/                       # Static assets (models, HTML, icons)
├── 🤖 android/                      # Android platform-specific code
├── 🍎 ios/                          # iOS platform-specific code
├── 🪟 windows/                      # Windows desktop support
├── 🌐 web/                          # Web platform support
├── 🐧 linux/                        # Linux desktop support
├── 🍏 macos/                        # macOS desktop support
├── 📄 pubspec.yaml                  # Flutter dependencies & asset declarations
├── 📄 pubspec.lock                  # Locked dependency versions
├── 📄 analysis_options.yaml         # Dart analyzer rules
├── 📄 README.md                     # Project readme
├── 📄 MODELS_AND_EQUATIONS.md       # ML model documentation
├── 📄 ML_SETUP.md                   # ML setup instructions
├── 📄 REVIEW_PREP.md                # Review preparation notes
├── 📄 dev_run.ps1                   # PowerShell dev launch script
├── 📄 run_backend.bat               # Backend launch script (Windows)
├── 📄 run_mobile.bat                # Mobile launch script (Windows)
└── 📄 run_windows.bat               # Desktop launch script (Windows)
```

### `/lib` — Application Source Code (Core)

```
lib/
├── 🚀 main.dart                     # App entry point, route table, provider setup
├── ⚙️ app_config.dart               # API URLs, thresholds, timeouts
├── 🎨 theme.dart                    # Complete design system (colors, typography, tokens)
│
├── 📄 models/                       # Data models (plain Dart classes)
│   ├── user_model.dart              # User account (id, name, email, role)
│   ├── user_role.dart               # Role enum (child, teacher, therapist, parent, admin)
│   ├── emotion_result.dart          # Single emotion detection result
│   ├── emotion_log_model.dart       # Emotion history log entry
│   ├── game_score.dart              # Game score + progress tracking
│   ├── game_progress_model.dart     # Aggregated game progress
│   ├── mood_entry.dart              # Mood journal entry
│   ├── chat_message.dart            # Chatbot message
│   ├── quest.dart                   # Kindness quest definition
│   ├── social_story.dart            # Social story card
│   ├── scenario_question.dart       # Scenario game question
│   └── behavior_guide_item.dart     # Behavior guide entry
│
├── 🔌 providers/                    # State management (ChangeNotifier)
│   ├── auth_provider.dart           # Login/signup, current user, session state
│   ├── settings_provider.dart       # App settings (theme, TTS, API URL, backend toggle)
│   ├── language_provider.dart       # Language switching (EN ↔ HI)
│   ├── emotion_history_provider.dart # In-memory emotion scan history
│   ├── game_provider.dart           # Game scores, badges, progress
│   ├── role_provider.dart           # Current user role
│   ├── chatbot_provider.dart        # Chatbot conversation state
│   └── onboarding_provider.dart     # First-launch onboarding state
│
├── 🛠️ services/                     # Business logic & external integrations
│   ├── ml_service.dart              # On-device TFLite emotion inference
│   ├── deepface_service.dart        # Cloud DeepFace API client
│   ├── face_detector_service.dart   # OpenCV-based face cropping
│   ├── auth_service.dart            # Authentication logic (bcrypt + SQLite)
│   ├── tts_service.dart             # Text-to-Speech wrapper
│   ├── audio_feedback_service.dart  # Sound effects for games
│   └── email_service.dart           # Email compose integration
│
├── 💾 database/                     # Persistence layer
│   └── database_helper.dart         # SQLite via sqflite — 766 lines
│       ├── Users table              #   id, name, email, password_hash, role
│       ├── Emotion Logs table       #   user_id, emotion, confidence, timestamp
│       ├── Game Scores table        #   user_id, game_id, score, timestamp
│       ├── Teacher-Student Map      #   teacher_id ↔ student_id assignment
│       ├── Behavior Triggers        #   teacher notes on student behaviors
│       ├── Session Notes            #   classroom session observations
│       ├── Therapist Messages       #   therapist ↔ parent communication
│       └── Therapy Goals            #   goal tracking per client
│
├── 🌍 localization/                 # Internationalization
│   ├── app_localizations.dart       # translate() function
│   ├── english.dart                 # 200+ English strings
│   ├── hindi.dart                   # 200+ Hindi translations
│   └── language_controller.dart     # Language state controller
│
├── 🧩 shared/                       # Shared utilities
│   └── emotions.dart                # Emotion labels, emojis, helpers
│
├── 🎨 widgets/                      # Reusable UI components
│   ├── aakar_widgets.dart           # PulseButton, GlassCard, EmotionTheme
│   ├── kid_widgets.dart             # Child-friendly animated components
│   ├── emotion_buddy.dart           # Animated emotion mascot
│   ├── animated_emotion_chip.dart   # Animated emotion label chips
│   ├── animated_typing_indicator.dart # Chat typing dots
│   ├── confetti_overlay.dart        # Celebration confetti
│   ├── particle_background.dart     # Animated particle effects
│   ├── step_indicator.dart          # Multi-step progress indicator
│   └── app_logo.dart                # App logo widget
│
└── 📱 pages/                        # ALL screens (see breakdown below)
```

### `/lib/pages` — Screen Pages (Detailed)

```
pages/
├── 🏠 splash_screen.dart            # Animated launch screen
├── 🏠 home_page.dart                # Main navigation hub
├── 🏠 dashboard_page.dart           # Role-based dashboard router
├── 🔐 role_selection_page.dart      # Choose role (child/teacher/therapist/parent)
│
├── 🔐 auth/                         # Authentication screens
│   ├── login_page.dart              # Login with email + password
│   ├── signup_page.dart             # Registration with role selection
│   └── role_selection_page.dart     # Role picker
│
├── 🧠 detect_page.dart              # Photo-based emotion detection (TFLite + DeepFace)
├── 📡 mobile_emotion_screen.dart    # Live real-time emotion detection (WebView)
├── 📊 results_page.dart             # Emotion result display with charts
├── 📷 camera_page.dart              # Camera capture interface
│
├── 📋 dashboards/                   # Role-specific dashboard shells
│   ├── child_dashboard.dart         # 👧 Child: games, activities, buddy
│   ├── teacher_dashboard.dart       # 👩‍🏫 Teacher: 5-tab navigation
│   ├── therapist_dashboard.dart     # 🧑‍⚕️ Therapist: 4-tab navigation
│   └── parent_dashboard.dart        # 👨‍👩‍👧 Parent: 4-tab navigation
│
├── 👩‍🏫 teacher/                      # Teacher sub-pages (10 pages)
│   ├── student_profiles_page.dart   # View/assign students
│   ├── emotion_progress_page.dart   # Student emotion learning progress
│   ├── classroom_session_page.dart  # Real-time classroom monitor
│   ├── behavior_trigger_page.dart   # Log behavior triggers
│   ├── session_notes_page.dart      # Session observation notes
│   ├── parent_communication_page.dart # Message parents
│   ├── therapy_coordination_page.dart # Coordinate with therapists
│   ├── ai_recommendations_page.dart # AI-generated exercise suggestions
│   ├── activity_library_page.dart   # Curated activity catalog
│   └── report_generator_page.dart   # Generate PDF reports
│
├── 🧑‍⚕️ therapist/                   # Therapist sub-pages (8 pages)
│   ├── child_profile_page.dart      # Detailed client profile
│   ├── emotion_analytics_page.dart  # Emotion trend analytics
│   ├── session_history_page.dart    # Therapy session logs
│   ├── therapy_goals_page.dart      # Goal setting & tracking
│   ├── parent_messages_page.dart    # Parent communication
│   ├── ai_recommendations_page.dart # AI therapy suggestions
│   ├── replay_library_page.dart     # Session recording library
│   └── pdf_report_page.dart         # Export client reports as PDF
│
├── 👨‍👩‍👧 parent/                      # Parent sub-pages (5 pages)
│   ├── parent_home_tab.dart         # Emotion stats, resources, strategies
│   ├── parent_messages_tab.dart     # Therapist message inbox
│   ├── parent_reports_tab.dart      # Child progress reports
│   ├── parent_videos_tab.dart       # Educational video library
│   └── therapy_centers_page.dart    # Nearby therapy center finder
│
├── 🎮 games/                        # Educational games
│   ├── game_menu_page.dart          # Game launcher menu
│   ├── face_emotion_game.dart       # "Guess the Emotion" face game
│   ├── memory_game_page.dart        # Emotion memory card matching
│   ├── scenario_game_page.dart      # Social scenario decision game
│   ├── rewards_page.dart            # Badges & achievements
│   └── basic/                       # 14 cognitive skill games
│       ├── letter_tracing_game.dart
│       ├── uppercase_lowercase_game.dart
│       ├── flash_cards_game.dart
│       ├── spellings_game.dart
│       ├── jigsaw_game.dart
│       ├── maze_game.dart
│       ├── block_designs_game.dart
│       ├── patterns_game.dart
│       ├── match_pictures_game.dart
│       ├── fluent_matching_game.dart
│       ├── puzzle_frame_game.dart
│       ├── sorting_game.dart
│       └── basic_game_shell.dart    # Shared game wrapper
│
├── 🤖 chatbot/
│   └── chatbot_page.dart            # AI emotion support chatbot
│
├── 📖 guide/
│   └── behavior_guide_page.dart     # Behavior understanding guide
│
├── 📈 analytics/
│   └── analytics_page.dart          # Emotion history & charts
│
├── 🧘 zen_zone_page.dart            # Calming sensory zone
├── 📔 mood_journal_page.dart        # Daily mood journaling
├── 📚 social_story_page.dart        # Social stories viewer
├── 🎨 drawing_page.dart             # Free drawing canvas
├── 💝 kindness_quest_page.dart      # Kindness quest missions
├── ⚙️ settings_page.dart            # App settings (theme, TTS, backend)
├── ℹ️ about_page.dart               # About the app
│
├── 🔐 admin/
│   └── admin_dashboard.dart         # Admin management panel
│
├── 🎓 onboarding/                   # First-launch tutorial
└── 🎁 extras/                       # Additional features
```

### `/backend` — Python Backend

```
backend/
├── main.py                          # FastAPI server (252 lines)
│   ├── POST /analyze-emotion        #   Core emotion detection endpoint
│   ├── GET  /                       #   Health check
│   └── GET  /emotion-history/{id}   #   User emotion history
├── requirements.txt                 # Python dependencies (fastapi, deepface, opencv)
├── deploy.md                        # EC2 deployment instructions
└── venv/                            # Python virtual environment
```

### `/assets` — Static Assets

```
assets/
├── emotion_detection.html           # WebView HTML for live detection
├── icon/                            # App launcher icons
│   └── app_icon.png
└── models/
    └── face-api/                    # face-api.js model weights
        ├── face-api.min.js          # face-api.js library (664 KB)
        ├── tiny_face_detector_model-shard1
        ├── tiny_face_detector_model-weights_manifest.json
        ├── face_expression_model-shard1
        └── face_expression_model-weights_manifest.json
```

---

## 4. Workflow Explanation

### 4.1 User Registration & Login Flow

```mermaid
sequenceDiagram
    participant U as User
    participant App as Flutter App
    participant Auth as AuthProvider
    participant DB as SQLite Database

    U->>App: Open app
    App->>App: Show Splash Screen (2s)
    App->>App: Check auth state
    alt Not logged in
        App->>U: Show Role Selection
        U->>App: Select role (e.g., "Child")
        App->>U: Show Signup Form
        U->>App: Enter name, email, password
        App->>Auth: signup(name, email, password, role)
        Auth->>DB: INSERT INTO users (bcrypt hash)
        DB-->>Auth: User created (id=5)
        Auth-->>App: Login success
        App->>U: Navigate to Child Dashboard
    else Already logged in
        App->>Auth: Check stored session
        Auth->>DB: Query user by ID
        DB-->>Auth: User data
        App->>U: Navigate to role-specific dashboard
    end
```

### 4.2 Emotion Detection Flow (Cloud Mode)

```mermaid
sequenceDiagram
    participant U as User
    participant DP as DetectPage
    participant SVC as DeepFaceService
    participant API as FastAPI Backend
    participant DF as DeepFace + OpenCV

    U->>DP: Take photo / pick from gallery
    DP->>DP: Show "Analyzing..." animation
    DP->>SVC: analyze(imageFile, userId)
    SVC->>SVC: Compress image to ≤500KB JPEG
    SVC->>API: POST /analyze-emotion (multipart)
    API->>DF: Haar cascade → crop face (224×224)
    DF->>DF: DeepFace.analyze(detector=MTCNN)
    DF->>DF: Apply neutral penalty (×0.3)
    DF->>DF: Fear↔Surprise heuristic
    DF->>DF: Linear normalization (0.0–1.0)
    API-->>SVC: {"emotion":"Happy","confidence":0.82,"all_emotions":{...}}
    SVC-->>DP: Map<String, double>
    DP->>DP: Save to EmotionHistoryProvider
    DP->>DP: Save to SQLite emotion_logs
    DP->>U: Show result with emoji, bars, "tends between" card
```

### 4.3 Live Emotion Detection Flow (WebView)

```mermaid
sequenceDiagram
    participant U as User
    participant FLT as Flutter (MobileEmotionScreen)
    participant WV as WebView (HTML + JS)
    participant FA as face-api.js

    FLT->>FLT: Request camera permission
    FLT->>WV: Load emotion_detection.html
    FLT->>WV: Inject face-api.min.js as base64
    FLT->>WV: Inject model weights as base64
    WV->>WV: Set __faceApiReady = true
    WV->>WV: Set __modelDataReady = true
    WV->>FA: Load TinyFaceDetector from __modelData
    WV->>FA: Load FaceExpressionNet from __modelData
    WV->>WV: Start camera (getUserMedia)
    
    loop Every 400ms
        WV->>FA: detectAllFaces(video).withFaceExpressions()
        FA-->>WV: [{detection: box, expressions: {happy: 0.8, ...}}]
        WV->>WV: Draw bounding box on canvas
        WV->>WV: Update emotion bars UI
        WV->>FLT: EmotionChannel.postMessage(JSON)
        FLT->>FLT: Parse result → EmotionResult
        FLT->>FLT: Save to EmotionHistoryProvider
    end
```

### 4.4 Teacher–Student Data Flow

```mermaid
sequenceDiagram
    participant T as Teacher
    participant TD as TeacherDashboard
    participant DB as SQLite Database
    participant C as Child (Student)

    T->>TD: Open Student Profiles tab
    TD->>DB: getStudentsByTeacher(teacherId)
    DB-->>TD: [{id:5, name:"Gaurav", email:...}]
    TD->>T: Show student cards

    T->>TD: Tap "Assign Student" (+)
    TD->>DB: getUsersByRole("child")
    DB-->>TD: All child accounts
    TD->>T: Show assignment dialog
    T->>TD: Select student → confirm
    TD->>DB: assignStudentToTeacher(teacherId, studentId)

    Note over C,DB: Meanwhile, child uses the app...
    C->>DB: Emotion scan → INSERT emotion_logs
    C->>DB: Game play → INSERT game_scores

    T->>TD: Open Emotion Progress tab
    TD->>DB: getEmotionLogsByUser(studentId)
    DB-->>TD: [{emotion:"Happy", confidence:0.9, timestamp:...}]
    TD->>T: Show emotion charts & progress
```

---

## 5. Diagrams

### 5.1 System Architecture Diagram

```mermaid
graph TB
    subgraph Client["📱 Client (Flutter)"]
        direction TB
        SPLASH[Splash Screen] --> AUTH[Auth Flow]
        AUTH --> DASH[Role-Based Dashboard]
        
        DASH --> CHILD[Child Dashboard]
        DASH --> TEACHER[Teacher Dashboard]
        DASH --> THERA[Therapist Dashboard]
        DASH --> PARENT[Parent Dashboard]
        
        CHILD --> GAMES[🎮 15+ Games]
        CHILD --> DETECT[🎭 Emotion Detection]
        CHILD --> JOURNAL[📔 Mood Journal]
        CHILD --> ZEN[🧘 Zen Zone]
        
        DETECT --> TFLITE[On-Device TFLite]
        DETECT --> CLOUD[Cloud DeepFace]
        DETECT --> LIVE[Live WebView]
    end
    
    subgraph Storage["💾 Local Storage"]
        SQLITE[(SQLite)]
        HIVECACHE[(Hive Cache)]
    end
    
    subgraph Server["🖥️ Backend"]
        FASTAPI[FastAPI :8000]
        DEEPFACE[DeepFace Engine]
        OPENCV[OpenCV Haar]
    end
    
    Client --> Storage
    CLOUD --> FASTAPI
    FASTAPI --> OPENCV
    OPENCV --> DEEPFACE
```

### 5.2 Database Schema Diagram

```mermaid
erDiagram
    USERS {
        int id PK
        string name
        string email UK
        string password_hash
        string role
        string created_at
    }
    
    EMOTION_LOGS {
        int id PK
        int user_id FK
        string emotion
        float confidence
        string all_probabilities
        string detection_type
        string timestamp
    }
    
    GAME_SCORES {
        int id PK
        int user_id FK
        string game_id
        int score
        int stars
        string timestamp
    }
    
    TEACHER_STUDENT_MAP {
        int id PK
        int teacher_id FK
        int student_id FK
        string assigned_at
    }
    
    BEHAVIOR_TRIGGERS {
        int id PK
        int teacher_id FK
        int student_id FK
        string trigger_type
        string description
        string severity
        string timestamp
    }
    
    SESSION_NOTES {
        int id PK
        int teacher_id FK
        string title
        string content
        string timestamp
    }
    
    THERAPIST_MESSAGES {
        int id PK
        int therapist_id FK
        int parent_id FK
        string message
        string sender_role
        string timestamp
    }
    
    THERAPY_GOALS {
        int id PK
        int therapist_id FK
        int child_id FK
        string goal_title
        string status
        string created_at
    }
    
    USERS ||--o{ EMOTION_LOGS : "has"
    USERS ||--o{ GAME_SCORES : "plays"
    USERS ||--o{ TEACHER_STUDENT_MAP : "teaches/assigned"
    USERS ||--o{ BEHAVIOR_TRIGGERS : "logged by/for"
    USERS ||--o{ SESSION_NOTES : "writes"
    USERS ||--o{ THERAPIST_MESSAGES : "sends/receives"
    USERS ||--o{ THERAPY_GOALS : "sets/has"
```

### 5.3 Navigation Flow Diagram

```mermaid
graph TD
    SPLASH[🟣 Splash Screen] --> ROLE{Role Selection}
    ROLE --> LOGIN[🔐 Login]
    ROLE --> SIGNUP[📝 Signup]
    LOGIN --> ROUTER{Dashboard Router}
    SIGNUP --> ROUTER
    
    ROUTER -->|role=child| CD[👧 Child Dashboard]
    ROUTER -->|role=teacher| TD[👩‍🏫 Teacher Dashboard]
    ROUTER -->|role=therapist| THD[🧑‍⚕️ Therapist Dashboard]
    ROUTER -->|role=parent| PD[👨‍👩‍👧 Parent Dashboard]
    ROUTER -->|role=admin| AD[🔧 Admin Dashboard]
    
    CD --> GAMES[🎮 Game Menu]
    CD --> DETECT[🎭 Detect Emotion]
    CD --> LIVE[📡 Live Detection]
    CD --> MOOD[📔 Mood Journal]
    CD --> ZEN[🧘 Zen Zone]
    CD --> DRAW[🎨 Drawing]
    CD --> STORIES[📚 Social Stories]
    CD --> QUEST[💝 Kindness Quest]
    CD --> BOT[🤖 Chatbot]
    
    GAMES --> G1[Face Emotion Game]
    GAMES --> G2[Memory Game]
    GAMES --> G3[Scenario Game]
    GAMES --> G4[14 Basic Games]
    
    TD --> SP[Student Profiles]
    TD --> EP[Emotion Progress]
    TD --> CS[Classroom Sessions]
    TD --> MORE[More: Triggers, Notes, Reports...]
    
    THD --> CP[Client Profiles]
    THD --> EA[Emotion Analytics]
    THD --> SH[Session History]
    THD --> TG[Therapy Goals]
```

### 5.4 Provider State Management Diagram

```mermaid
graph LR
    subgraph Providers["🔌 Provider Layer"]
        AP[AuthProvider]
        SP[SettingsProvider]
        LP[LanguageProvider]
        EHP[EmotionHistoryProvider]
        GP[GameProvider]
        RP[RoleProvider]
        CP[ChatbotProvider]
        OP[OnboardingProvider]
    end
    
    subgraph Storage["💾 Storage"]
        SQL[(SQLite)]
        HIVE[(Hive)]
        PREFS[(SharedPreferences)]
    end
    
    AP -->|users table| SQL
    EHP -->|emotion_logs| SQL
    GP -->|game_scores| SQL
    SP -->|settings| PREFS
    LP -->|language pref| PREFS
    OP -->|onboarding state| HIVE
    CP -->|chat history| HIVE
```

---

## 6. Technical Terms & Definitions

| Term | Definition |
|------|-----------|
| **Flutter** | Google's UI framework for building apps that run on mobile, web, and desktop from a single codebase |
| **Dart** | The programming language used by Flutter, similar to Java/JavaScript |
| **Widget** | Every visible element in Flutter — a button, text, image, or entire screen is a "widget" |
| **Provider** | A state management solution that lets different parts of the app share and react to data changes |
| **ChangeNotifier** | A Dart class that "notifies" the UI whenever its data changes, causing a rebuild |
| **SQLite** | A lightweight, file-based database that stores data directly on the device (no server needed) |
| **Hive** | A fast key-value storage for Flutter, used for caching small amounts of data |
| **SharedPreferences** | Simple key-value storage for small settings like theme preference or language choice |
| **TFLite** | TensorFlow Lite — Google's ML framework for running AI models on mobile devices |
| **DeepFace** | A Python library for facial emotion detection using deep learning models |
| **face-api.js** | A JavaScript library that detects faces and expressions directly in the browser (or WebView) |
| **FastAPI** | A modern Python web framework for building REST APIs quickly and efficiently |
| **WebView** | A component that displays web content (HTML/JS) inside a native mobile app |
| **REST API** | A way for the app to communicate with the backend server over HTTP (GET, POST, etc.) |
| **Haar Cascade** | A classical computer vision algorithm for detecting faces in images |
| **MTCNN** | Multi-task Cascaded Convolutional Networks — a deep learning face detector |
| **FER2013** | Facial Expression Recognition 2013 — the dataset used to train the emotion model |
| **bcrypt** | A secure password hashing algorithm that protects stored passwords |
| **Route** | A screen or page in the app, identified by a path like `/login` or `/detect` |
| **Hot Reload** | Flutter's ability to instantly show code changes without restarting the app |
| **adb reverse** | A command that creates a network tunnel from a phone to a PC over USB |
| **Scaffold** | Flutter's basic page layout widget that provides an app bar, body, and bottom navigation |
| **Localization (L10N)** | Making the app work in multiple languages (English and Hindi in Aakar) |

---

## 7. Technologies Used

### Frontend (Flutter/Dart)

| Technology | Version | Purpose |
|-----------|---------|---------|
| **Flutter** | 3.x | Cross-platform UI framework |
| **Dart** | ^3.9.2 | Programming language |
| **Provider** | ^6.1.2 | State management |
| **sqflite** | ^2.3.0 | SQLite database |
| **Hive** | ^2.2.3 | Fast local key-value cache |
| **SharedPreferences** | ^2.3.2 | Simple settings storage |
| **Google Fonts** | ^6.2.1 | Premium typography (Inter, Outfit, Poppins) |
| **FL Chart** | ^0.69.0 | Beautiful interactive charts |
| **camera** | ^0.11.0 | Camera access |
| **image_picker** | ^1.2.0 | Gallery/camera image selection |
| **permission_handler** | ^12.0.1 | Runtime permission management |
| **WebView Flutter** | ^4.10.0 | Embed HTML/JS in-app |
| **tflite_flutter** | ^0.11.0 | On-device ML inference |
| **flutter_tts** | ^4.0.2 | Text-to-Speech |
| **audioplayers** | ^6.5.1 | Game sound effects |
| **animate_do** | ^3.3.4 | Pre-built animations |
| **lottie** | ^3.1.2 | Lottie animation support |
| **confetti** | ^0.7.0 | Celebration effects |
| **pdf** | ^3.11.1 | PDF document generation |
| **printing** | ^5.13.3 | PDF printing/sharing |
| **http** | ^1.2.2 | HTTP client |
| **bcrypt** | ^1.2.0 | Secure password hashing |
| **uuid** | ^4.5.1 | Unique ID generation |
| **intl** | ^0.19.0 | Date/number formatting |
| **url_launcher** | ^6.3.0 | Open external URLs |

### Backend (Python)

| Technology | Purpose |
|-----------|---------|
| **FastAPI** | High-performance REST API framework |
| **DeepFace** | Facial emotion analysis engine |
| **OpenCV (cv2)** | Face detection, image processing |
| **NumPy** | Numerical operations for image data |
| **Uvicorn** | ASGI server to run FastAPI |

### AI/ML Models

| Model | Type | Size | Purpose |
|-------|------|------|---------|
| **TinyFaceDetector** | face-api.js | 193 KB | Lightweight face detection |
| **FaceExpressionNet** | face-api.js | 329 KB | 7-emotion classification |
| **DeepFace (FER)** | Python/Keras | ~500 MB | High-accuracy emotion detection |
| **Haar Cascade** | OpenCV | Built-in | Pre-processing face cropping |

### Detected Emotions (7 Classes)

| Emotion | Emoji | Color |
|---------|-------|-------|
| Happy | 😊 | `#F59E0B` (Amber) |
| Sad | 😢 | `#60A5FA` (Blue) |
| Angry | 😠 | `#EF4444` (Red) |
| Surprise | 😲 | `#A78BFA` (Purple) |
| Neutral | 😐 | `#94A3B8` (Gray) |
| Fear | 😨 | `#34D399` (Green) |
| Disgust | 🤢 | `#5EEAD4` (Teal) |

---

## 8. Best Practices & Design Decisions

### 8.1 Architecture Decisions

| Decision | Rationale |
|----------|-----------|
| **Hybrid detection (on-device + cloud)** | On-device TFLite works offline; cloud DeepFace gives higher accuracy. User can toggle in Settings. |
| **SQLite over Firebase** | No internet dependency. Data stays on-device for privacy (important for children's data). |
| **Provider over BLoC/Riverpod** | Simpler for this project size. 8 providers are manageable without the complexity of BLoC. |
| **face-api.js in WebView** | Enables real-time live detection without needing to pipe every camera frame from Flutter to Python. |
| **Model injection via base64** | Avoids network dependency. Flutter reads model files from assets → injects as base64 into WebView → parsed by fetch polyfill. |
| **Role-based dashboards** | Each user role has fundamentally different needs. Separate dashboards prevent UI complexity. |

### 8.2 Security Considerations

| Practice | Implementation |
|----------|---------------|
| **Password hashing** | bcrypt with salt — passwords never stored in plaintext |
| **No external auth** | Self-contained auth via SQLite — no third-party dependency |
| **Local-first data** | All child data stays on-device by default |
| **Camera permissions** | Requested at runtime via `permission_handler`, graceful denial handling |
| **API CORS** | Backend allows `*` origins for development (restrict in production) |

### 8.3 Performance Optimizations

| Optimization | Details |
|-------------|---------|
| **Image compression** | Images resized to 512px and JPEG compressed to ≤500KB before sending to backend |
| **Detection throttling** | Live detection runs every 400ms (not per-frame) to prevent CPU overload |
| **Neutral penalty** | DeepFace's FER2013 model is biased toward "Neutral" — we apply a 0.3× penalty |
| **Fear/Surprise heuristic** | FER2013 confuses Fear and Surprise — heuristic correction applied |
| **Lazy model loading** | DeepFace models download on first use (~500MB), cached after |
| **const constructors** | Used throughout widgets to minimize rebuilds |

### 8.4 Scalability Considerations

| Aspect | Current | Future |
|--------|---------|--------|
| **Database** | Local SQLite per device | Cloud sync via Firebase/Supabase |
| **Backend** | Single FastAPI instance | Docker + auto-scaling on AWS |
| **Auth** | Local bcrypt | OAuth 2.0 (Google, Apple Sign-In) |
| **ML Model** | TFLite + DeepFace | Custom fine-tuned model on ASD-specific data |
| **Localization** | English + Hindi | Expandable to any language via `localization/` |

### 8.5 Design System

The app uses a cohesive design system defined in `theme.dart` (48,849 bytes):

| Token | Value | Usage |
|-------|-------|-------|
| **Primary** | `#7C4DFF` (Purple) | Buttons, active states, accents |
| **Background** | `#0D0D1A` (Navy) | Dark mode scaffold |
| **Surface** | `#1A1A2E` | Cards, containers |
| **Typography** | Inter, Outfit, Poppins | Via Google Fonts |
| **Radius** | 8px / 12px / 16px / 20px / 999px | Consistent corner rounding |
| **Animations** | 200ms / 300ms / 400ms | Standardized durations |

---

## How to Run the Project

### Prerequisites

- Flutter SDK ^3.9.2
- Python 3.10+ (for backend)
- Android Studio / VS Code
- Android device or emulator

### Terminal 1 — Backend

```powershell
cd backend
.\venv\Scripts\activate          # Windows
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### Terminal 2 — Flutter App

```powershell
# With USB:
adb reverse tcp:8000 tcp:8000
flutter run

# Without USB (WiFi):
# Update lib/app_config.dart with your WiFi IP
flutter run
```

### Quick Test

```
# Test backend health:
curl http://localhost:8000/

# Expected:
{"status":"ok","service":"AAKAR Emotion Detection API","emotions":["Angry","Disgust","Fear","Happy","Neutral","Sad","Surprise"]}
```

---

> **Document prepared for the Aakar Final Year Project**
> **Team:** GauravisSerious | **Repository:** [github.com/GauravisSerious/Aakaar](https://github.com/GauravisSerious/Aakaar)
