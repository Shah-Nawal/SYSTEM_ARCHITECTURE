# 🔄 System Architecture Flow

## 📊 Data Flow Diagram

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   User Input    │───▶│  Flask Web App  │───▶│  ML Processing  │
│                 │    │                 │    │                 │
│ • Dashboard     │    │ • Routes        │    │ • Random Forest │
│ • Settings      │    │ • Templates     │    │ • Predictions   │
│ • Simulations   │    │ • API Endpoints │    │ • Calculations  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Web Browser   │◀───│   Dashboard     │◀───│  Priority List  │
│                 │    │                 │    │                 │
│ • Interactive   │    │ • Charts        │    │ • Rankings      │
│ • Responsive    │    │ • Tables        │    │ • Scores        │
│ • Real-time     │    │ • Downloads     │    │ • Reports       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 🎯 Priority Calculation Process

```
Vehicle Data Input:
┌─────────────────────────────────────────────────────────────┐
│ • Battery Level (SOC)     • Location (GPS)                  │
│ • Time of Day            • Day of Week                      │
│ • Demand Score          • Distance to Hub                  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │  ML Prediction  │
                    │                 │
                    │ • Minutes to    │
                    │   20% Battery   │
                    │ • Accuracy      │
                    │   Metrics       │
                    └─────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │ Priority Score  │
                    │                 │
                    │ • 60% Urgency   │
                    │ • 25% Demand    │
                    │ • 15% Proximity │
                    └─────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │ Final Rankings  │
                    │                 │
                    │ • Top 50 List   │
                    │ • Dispatch      │
                    │   Priority      │
                    └─────────────────┘
```

## 🏗️ Component Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Frontend Layer                            │
├─────────────────────────────────────────────────────────────┤
│ • HTML Templates    • CSS Styling    • JavaScript          │
│ • Bootstrap UI      • Plotly Charts   • Interactive Controls │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                         │
├─────────────────────────────────────────────────────────────┤
│ • Flask Routes      • Request Handling  • Response Formatting│
│ • Template Engine  • Static Files     • Error Handling     │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Business Logic Layer                     │
├─────────────────────────────────────────────────────────────┤
│ • Data Loading      • Priority Calculation • File Management│
│ • Configuration     • Simulation Engine   • Security       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Machine Learning Layer                   │
├─────────────────────────────────────────────────────────────┤
│ • Random Forest     • Data Preprocessing  • Model Training  │
│ • Predictions       • Feature Engineering • Validation      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Data Layer                               │
├─────────────────────────────────────────────────────────────┤
│ • CSV Files         • Configuration Files • Environment     │
│ • Synthetic Data    • Log Files          • Cache           │
└─────────────────────────────────────────────────────────────┘
```

## 🎮 User Interaction Flow

```
User Opens Dashboard
         │
         ▼
┌─────────────────┐
│ View Current    │
│ Vehicle Status  │
└─────────────────┘
         │
         ▼
┌─────────────────┐
│ Run Simulation  │
│ (Optional)      │
└─────────────────┘
         │
         ▼
┌─────────────────┐
│ Adjust Settings │
│ (Optional)      │
└─────────────────┘
         │
         ▼
┌─────────────────┐
│ Download Reports│
│ (Optional)      │
└─────────────────┘
```

## 🔧 Configuration System

```
Environment Detection:
┌─────────────────┐
│ FLASK_ENV=      │
│ • development   │
│ • production    │
│ • testing       │
└─────────────────┘
         │
         ▼
┌─────────────────┐
│ Load Config:    │
│ • Debug Mode    │
│ • Security      │
│ • Paths         │
│ • Defaults      │
└─────────────────┘
         │
         ▼
┌─────────────────┐
│ Apply Settings: │
│ • Environment   │
│ • Variables     │
│ • Overrides     │
└─────────────────┘
```

## 📈 Performance Metrics

```
ML Model Performance:
┌─────────────────┐
│ • MAE (Mean     │
│   Absolute      │
│   Error)        │
│ • R² Score      │
│ • Accuracy      │
└─────────────────┘

System Performance:
┌─────────────────┐
│ • Response Time │
│ • Throughput    │
│ • Memory Usage  │
│ • CPU Usage     │
└─────────────────┘

Business Metrics:
┌─────────────────┐
│ • Vehicle Count │
│ • Zone Coverage │
│ • Priority      │
│   Accuracy      │
└─────────────────┘
```
