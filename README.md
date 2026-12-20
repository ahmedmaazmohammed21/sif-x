# SIF-X — Safety Intelligence Platform

<p align="center">
  <strong>AI-Powered Industrial Safety Intelligence & SIF Prevention Platform</strong>
</p>

<p align="center">
  Transforming industrial safety data into actionable intelligence to identify risks, detect precursors, and prevent Serious Injuries and Fatalities.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Express.js-4.21-000000?logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/Google_Gemini-AI-8E75B2?logo=googlegemini&logoColor=white" />
  <img src="https://img.shields.io/badge/License-Apache--2.0-blue" />
</p>

---

## Overview

**SIF-X (Safety Intelligence Platform)** is an AI-powered industrial safety management and intelligence platform designed to help organizations identify potential Serious Injury and Fatality (SIF) events before they escalate into major incidents.

Traditional safety management systems often focus on recording incidents after they happen. SIF-X aims to move beyond reactive reporting by connecting safety observations, near misses, hazard reports, precursor patterns, and barrier failures into a unified intelligence environment.

The platform provides safety professionals, supervisors, workers, and management teams with tools to understand emerging risks, monitor critical safety barriers, investigate incidents, and prioritize preventive actions.

### Core Objective

- Identify potential SIF precursors.
- Detect recurring unsafe conditions and operational patterns.
- Monitor critical safety barrier health.
- Generate AI-assisted safety insights.
- Support proactive risk reduction.
- Improve safety decision-making through centralized intelligence.

## Key Features

### 1. Role-Based Dashboards

Dedicated dashboards for different organizational roles:

- HSE Professionals — Centralized safety command center.
- Supervisors — Operational safety monitoring.
- Workers — Safety reporting and communication.
- Managers — Executive-level safety intelligence.
- Administrators — User and system management.

### 2. Safety Report Management

Centralized reporting and monitoring for:

- Near misses
- Unsafe acts
- Hazard observations
- Barrier failures
- Incidents

Includes report details, evidence notes, risk scores, SIF potential classifications, and corrective action tracking.

### 3. SIF Precursor Intelligence

Identify potential warning signs before serious incidents occur.

Capabilities include:

- Precursor pattern monitoring.
- Risk trend analysis.
- Supporting evidence identification.
- Similar historical report association.
- Precursor relationship visualization.
- Recommended preventive interventions.

### 4. Safety Barrier Intelligence

Monitor the condition and effectiveness of critical safety barriers.

Features include:

- Barrier health scoring.
- Failure frequency monitoring.
- Risk contribution analysis.
- Affected activity identification.
- Site-level barrier monitoring.
- Repeated barrier failure identification.

### 5. Risk Intelligence

Provides centralized risk analysis through:

- Risk ranking.
- Risk heatmaps.
- Site-level risk comparisons.
- Activity-based risk analysis.
- Critical risk identification.

### 6. AI-Powered Safety Copilot

An integrated AI assistant powered by Google's Gemini API.

Designed to help users:

- Understand safety observations.
- Explore reported hazards.
- Obtain contextual safety insights.
- Review risk-related information.
- Support safety decision-making.

### 7. AI-Assisted Incident Investigation

Investigation support with structured outputs:

- Incident summaries.
- Event timelines.
- Contributing factors.
- Five Whys analysis.
- Bow-Tie analysis.
- Failed barrier identification.
- Corrective and preventive actions.

### 8. Early Warning & Alert Center

Monitor emerging and recurring safety concerns.

Includes:

- Criticality-based alerts.
- Supporting evidence.
- Affected sites and activities.
- Recommended actions.
- Alert acknowledgment and resolution.

### 9. Intervention Simulator

Explore the potential impact of different preventive safety interventions.

Simulation parameters include:

- Barrier failure reduction.
- Inspection frequency.
- Training coverage.
- Precursor reduction.
- Isolation verification improvements.

The simulator provides projected risk changes, estimated implementation costs, and impact summaries. These are model-based estimates, not validated operational forecasts.

### 10. Action Tracking

Centralized corrective and preventive action management.

- Assign responsibilities.
- Track action priorities.
- Monitor due dates.
- Update completion status.
- Record verification information.
- Connect actions with safety reports.

### 11. AI Safety Brief Generator

Generate structured safety briefs to support operational safety communication and pre-work discussions.

### 12. Administration & Audit Monitoring

Includes:

- User management.
- Role management.
- Organizational taxonomy.
- System health information.
- Audit log monitoring.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| React 19 | Frontend application |
| TypeScript | Type-safe development |
| Vite | Frontend tooling |
| Tailwind CSS 4 | UI styling |
| Express.js | Backend API |
| Node.js | Server runtime |
| Google Gemini API | AI-powered capabilities |
| Recharts | Data visualization |
| Lucide React | Interface icons |
| Motion | UI animations |

## System Architecture

SIF-X follows a frontend-and-backend architecture.

```text
                 SIF-X PLATFORM
                       |
          +------------+------------+
          |                         |
     React Frontend             User Interface
          |                         |
          +------------+------------+
                       |
                 Express Server
                       |
          +------------+------------+
          |            |            |
       REST APIs    AI Services   Data Store
          |            |            |
          |       Google Gemini    In-Memory
          |            API          State
          |            |
          +------------+
                       |
              Safety Intelligence
                       |
          +------------+------------+
          |            |            |
       SIF Risk     Precursor     Barrier
       Analysis    Intelligence  Monitoring
          |            |            |
          +------------+------------+
                       |
              Actions & Reporting
```

## Project Structure

```text
sif-x/
│
├── src/
│   ├── components/
│   │   ├── auth/
│   │   ├── layout/
│   │   ├── dashboard/
│   │   ├── reports/
│   │   ├── precursors/
│   │   ├── barriers/
│   │   ├── risk/
│   │   ├── alerts/
│   │   ├── simulator/
│   │   ├── actions/
│   │   ├── copilot/
│   │   ├── investigation/
│   │   ├── safetyBrief/
│   │   └── admin/
│   │
│   ├── data/
│   │   └── seedData.ts
│   │
│   ├── lib/
│   │   ├── api.ts
│   │   ├── authContext.tsx
│   │   └── i18n.tsx
│   │
│   ├── App.tsx
│   ├── main.tsx
│   ├── index.css
│   └── types.ts
│
├── assets/
├── server.ts
├── package.json
├── tsconfig.json
├── vite.config.ts
├── .env.example
└── README.md
```

## Getting Started

### Prerequisites

- Node.js
- npm
- Google Gemini API key (for Gemini-powered functionality)

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/sif-x-safety-intelligence-platform.git
```

**2. Navigate into the project**

```bash
cd sif-x-safety-intelligence-platform
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure environment variables**

Create a `.env` file in the project root.

```env
GEMINI_API_KEY=your_gemini_api_key
APP_URL=http://localhost:3000
```

Never commit your actual API key or other secrets to GitHub.

**5. Start the development server**

```bash
npm run dev
```

The application runs using the Express server with Vite development middleware.

## AI Integration

SIF-X integrates Google's Gemini API through the `@google/genai` SDK.

AI-assisted functionality includes:

- Safety copilot responses.
- Incident investigation assistance.
- Safety image analysis.
- Safety brief generation.
- Contextual safety intelligence.

The backend includes retry handling for certain temporary API failures and fallback behavior when Gemini is unavailable.

AI-generated outputs are intended to support human review, not replace qualified safety professionals.

## Data & Implementation Notes

The current project includes synthetic demonstration data covering safety reports, users, barriers, precursor patterns, alerts, and corrective actions.

The backend currently maintains its application state in memory. Data changes are not guaranteed to persist across server restarts.

Authentication and user-management flows are prototype implementations and should not be considered production-secure identity management.

The application has not been validated for real industrial safety operations.

## Security & Safety Considerations

Industrial safety systems require strong security and operational validation.

Before production deployment, the platform would need:

- Secure authentication and session management.
- Role-based authorization enforced on backend routes.
- Persistent database storage.
- Input validation and API security controls.
- Secure secrets management.
- Audit log protection.
- AI output validation and human approval workflows.
- Industrial safety domain validation and testing.

## Future Improvements

Potential development directions include:

- PostgreSQL database integration.
- Production-grade authentication and authorization.
- Advanced AI-based precursor detection.
- Historical incident pattern analysis.
- Improved explainable AI capabilities.
- Real-time notification infrastructure.
- Enterprise reporting and analytics.
- Cloud deployment and monitoring.
- Integration with industrial safety management systems.

## Disclaimer

SIF-X is an independent software prototype developed for educational, research, and demonstration purposes.

It is not a certified industrial safety management system and must not be used as the sole basis for operational safety decisions, hazard assessments, or emergency response.

All demonstration records and associated risk calculations should be treated as illustrative unless independently validated.

## License

This project is licensed under the Apache License 2.0.

---

<p align="center">
  <strong>SIF-X — From Safety Observations to Preventive Intelligence.</strong>
</p>

<p align="center">
  Building towards safer industrial operations through AI and data-driven insights.
</p>
