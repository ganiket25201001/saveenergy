# 🌿 SaveEnergy Frontend - UI Documentation

This documentation provides a deep dive into the **SaveEnergy** frontend architecture, design principles, and core features.

## 🖼️ UI Preview (Global Dashboard)
Below is the high-fidelity mockup of the **Eco Dashboard**, representing the core design language (Glassmorphism + Sustainability Focus) used throughout the application.

![SaveEnergy Dashboard Mockup](file:///C:/Users/Admin/.gemini/antigravity/brain/2985d984-3141-446e-84e0-c73454985fc7/saveenergy_dashboard_mockup_1775722944120.png)

---

## 🚀 Tech Stack
| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Foundation** | React 18 + Vite | Modern, blazing-fast local development and builds. |
| **Logic** | JavaScript (ESM) | Core application logic. |
| **Styling** | Tailwind CSS | Utility-first styling for the glassmorphism aesthetic. |
| **Animations** | Framer Motion | Smooth transitions and micro-interactions. |
| **Icons** | Lucide React | Minimalist, consistent icon set. |
| **Data Viz** | Recharts | Real-time carbon and cost plotting. |
| **State/API** | Axios + Context | API orchestration and global state management. |
| **Auth** | AWS Amplify | Integration with Cognito for secure identity management. |

---

## 📂 Project Structure
```bash
frontend/
├── public/              # Static assets (favicons, manifest)
├── src/
│   ├── components/      # Reusable UI building blocks
│   │   ├── Charts/      # Recharts wrappers (LiveLineChart)
│   │   ├── Dashboard/   # MetricCard, ConfirmationModal
│   │   └── Layout/      # Sidebar, Navbar, Shared Layout
│   ├── pages/           # High-level page components
│   │   ├── Dashboard    # Real-time metrics overview
│   │   ├── Resources    # AWS Resource inventory & control
│   │   ├── Carbon       # Environmental impact analysis
│   │   ├── Cost         # Financial breakdown
│   │   └── Recommendations # AI-driven GreenOps suggestions
│   ├── services/        # Backend communication (api.js)
│   ├── assets/          # Shared CSS and local images
│   └── App.jsx          # Routing and layout initialization
├── tailwind.config.js   # Custom theme (Eco-green palette)
└── vite.config.js       # Build and server configuration
```

---

## ⚡ Key Features & Pages

### 1. Eco Dashboard
The central hub for real-time sustainability metrics.
- **WebSocket Sync:** Updates carbon intensity and cost live without page refresh.
- **AI Status Tracking:** Monitors the state of the SageMaker-based sustainability engine (Provisioning → Online).

### 2. Cloud Inventory (`Resources.jsx`)
A comprehensive view of active AWS infrastructure.
- **State Control:** Start/Stop instances directly from the dashboard.
- **Real-time Performance:** Live CPU usage bars (color-coded for efficiency).

![Cloud Inventory Mockup](file:///C:/Users/Admin/.gemini/antigravity/brain/2985d984-3141-446e-84e0-c73454985fc7/cloud_inventory_mockup_1775723519705.png)

### 3. Environmental Impact (`Carbon.jsx`)
Deep-dive sustainability analytics.
- **Carbon Trends:** Time-series charts comparing usage vs. sustainability targets.
- **Regional Efficiency:** Highlighting the most eco-friendly AWS regions.

![Environmental Impact Mockup](file:///C:/Users/Admin/.gemini/antigravity/brain/2985d984-3141-446e-84e0-c73454985fc7/environmental_impact_mockup_1775723541721.png)

### 4. Cost Management (`Cost.jsx`)
Financial transparency and anomaly detection.
- **Spending Forecast:** Predictive modeling of monthly cloud spend.
- **Anomaly Detection:** Automated flagging of unusual cost spikes.

![Cost Management Mockup](file:///C:/Users/Admin/.gemini/antigravity/brain/2985d984-3141-446e-84e0-c73454985fc7/cost_management_mockup_1775723563912.png)

### 5. AI Optimization Center (`Recommendations.jsx`)
Actionable intelligence powered by AWS SageMaker.
- **Optimization Policies:** Automated suggestions for rightsizing and idle suspension.
- **Savings Target:** Clearly identified dollar and CO2 savings per recommendation.

![Optimization Center Mockup](file:///C:/Users/Admin/.gemini/antigravity/brain/2985d984-3141-446e-84e0-c73454985fc7/optimization_center_mockup_1775723585904.png)

---

## 🔧 Environment Configuration
The frontend communicates with the backend via environment variables defined in `.env`:
- `VITE_API_BASE_URL`: The entry point for the REST API.
- `VITE_WS_URL`: The WebSocket endpoint for live telemetry.
- `VITE_COGNITO_*`: AWS authentication parameters.

---

> [!TIP]
> **Developer Note:** All components are styled using the `fade-in` utility for smooth page transitions and the `glass` class for the premium transparent card effect.
