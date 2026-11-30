~## AI-Powered Team Workload Management Agent

An intelligent capacity planning and workload rebalancing assistant built using **Python** and **Streamlit**. It helps team leads and project managers monitor member bandwidth, identify over-allocated teammates, and automatically redistribute tasks for balanced execution.

## Key Features
- **Real-Time Workload Tracking:** Visualizes active tasks, story points, and utilization percentages per team member.
- **Bottleneck & Burnout Detection:** Flags overloaded members exceeding threshold capacity alongside underutilized teammates.
- **AI Rebalancing Engine:** Recommends optimal task reassignments based on current bandwidth, priority, and skill/role fit.
- **Interactive Dashboard:** Built with Streamlit for live filtering, simulation of task shifts, and instant state updates via local JSON persistence (`data.json`).

## Tech Stack
- **Language:** Python 3.x
- **Frontend / UI:** Streamlit
- **Data Storage:** JSON (`data.json`)

## Setup & Installation

1. **Clone the repository**
   ```bash
   git clone [https://github.com/Priti2008/ai-workload-agent.git](https://github.com/Priti2008/ai-workload-agent.git)
   cd ai-workload-agent
