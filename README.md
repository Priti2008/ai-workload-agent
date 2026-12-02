<div align="center">

# 🧠 AI Workload & Capacity Rebalancer
**Automated Team Bandwidth Monitoring, Bottleneck Detection & Explainable Task Reallocation**

![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.67+-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-7.2+-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![AI Agent](https://img.shields.io/badge/AI-Decision%20Support%20Agent-00C853?style=for-the-badge)

*An intelligent, human-in-the-loop capacity planning assistant built to prevent developer burnout, uncover hidden bandwidth, and optimize sprint execution.*

</div>

---

## 🎯 Problem Statement
In fast-paced engineering and project teams, tasks are often assigned statically without tracking real-time capacity. As sprint priorities shift:
- **Overloaded members** face burnout, context-switching fatigue, and missed deadlines.
- **Underutilized members** sit with spare bandwidth that goes unnoticed.
- **Project leads** lack instant, data-backed recommendations on *which* task to move and *who* can safely absorb it.

**AI Workload & Capacity Rebalancer** solves this by acting as an **explainable decision-support agent** that continuously evaluates team load and recommends optimal, constraint-aware task transfers.

---

## ✨ Key Features

| Feature | What It Does |
| :--- | :--- |
| **📊 Real-Time Utilization Tracking** | Computes live workload ratios ($\text{Assigned Hours} \div \text{Max Capacity}$) across every team member. |
| **🚨 Automated Risk & Bottleneck Detection** | Classifies team members into **Underutilized**, **Balanced**, and **Overloaded** zones to spot burnout early. |
| **🤖 Explainable AI Rebalancing Engine** | Matches transferable tasks from overloaded members to teammates with spare headroom and role/skill fit—showing clear before-and-after impact. |
| **📈 Interactive Plotly Analytics** | Renders dynamic capacity comparison charts and KPI cards inside a responsive Streamlit dashboard. |
| **⚡ One-Click Simulation & Persistence** | Apply AI recommendations or add/reassign tasks in a single click with instant updates saved to `data.json`. |

---

## 🧩 How the AI Agent Works

```text
┌─────────────────────┐     ┌──────────────────────────┐     ┌─────────────────────────┐     ┌──────────────────────┐
│  1. State Ingestion │ ──▶ │ 2. Capacity & Risk Eval  │ ──▶ │ 3. Rebalancing Policy   │ ──▶ │ 4. Action & Feedback │
│   (data.json)       │     │ (Utilization & Zones)    │     │ (Match & Score Targets) │     │ (Streamlit + Plotly) │
└─────────────────────┘     └──────────────────────────┘     └─────────────────────────┘     └──────────────────────┘
