# DSIE — Disaster Signal Intelligence & Emergency Escalation

[![Project](https://img.shields.io/badge/Project-DSIE-blueviolet?style=for-the-badge)](https://github.com/kestra-io/flows/tree/main/ai/dsie)
[![Powered by](https://img.shields.io/badge/Powered%20by-Kestra-blue?style=for-the-badge)](https://github.com/kestra-io)
[![Category](https://img.shields.io/badge/Category-Disaster%20Intelligence-brightgreen?style=for-the-badge)](https://github.com/kestra-io/flows/tree/main/ai)
[![Level](https://img.shields.io/badge/Level-Advanced-red?style=for-the-badge)](https://github.com/kestra-io/flows/tree/main/ai)
[![WeMakeDevs](https://img.shields.io/badge/WeMakeDevs-Community-6366f1?style=for-the-badge&logo=discord&logoColor=white)](https://www.wemakedevs.org/)

DSIE is a real-time, AI-powered disaster intelligence orchestration workflow built with Kestra. It monitors global disaster feeds, uses AI to generate structured intelligence, and automatically escalates emergency information by sending out a dashboard.

## 🤔 Why is DSIE Important?

During a disaster, timely and accurate information is critical for effective response. Manually monitoring various data sources is slow and inefficient. DSIE solves this by:

-   **Automating Data Collection**: Continuously monitors multiple disaster signal sources like GDACS, USGS, and ReliefWeb.
-   **Providing AI-driven Insights**: Leverages AI to analyze and structure raw data into actionable intelligence, including severity assessments and recommended actions.
-   **Enabling Rapid Escalation**: Automatically generates and sends an emergency dashboard to key stakeholders, ensuring that critical information is delivered without delay.

### 🚨 Act Faster = Save Lives 

In crisis management, the primary metric of success is lives saved and infrastructure preserved. The core Unique Selling Proposition (USP) of DSIE is **acting faster**. 

For government authorities, emergency medical teams, and disaster response organizations (like FEMA, NDRRMC, or Red Cross), DSIE provides a massive tactical advantage:
- **Eliminates the "Fog of War"**: Instead of analysts manually corroborating localized reports, DSIE continuously structures massive volumes of global unstructured data into clear intelligence.
- **Zero-Latency Escalation**: Responders receive a fully synthesized dashboard every 15 minutes detailing *Category*, *Location*, *AI Insights*, and *Severity*, rather than waiting hours for an internal briefing.
- **Predictive Deployment**: By delivering an AI-generated **Operational Impact Assessment** instantly, authorities can pre-emptively dispatch search-and-rescue units, medical aid, and relief materials before secondary local reports even arrive.

When disaster strikes, DSIE ensures authorities spend zero time *finding* the data, and 100% of their time *acting* on it.

## 💥 The Impact of DSIE

By automating disaster intelligence, DSIE can significantly improve emergency response capabilities:

-   **Faster Response Times**: Delivers real-time alerts and structured intelligence, enabling quicker decision-making.
-   **Improved Situational Awareness**: Consolidates data from multiple sources into a single, easy-to-understand dashboard.
-   **Enhanced Resource Allocation**: Provides operational impact assessments and readiness statuses to help prioritize and allocate resources effectively.
-   **Automated Intelligence**: Frees up personnel from manual data monitoring, allowing them to focus on response coordination.

## 🚀 The Power of Kestra

Kestra's orchestration capabilities are central to DSIE's effectiveness:

-   **Scheduled Triggers**: The workflow runs automatically on a 15-minute schedule, ensuring a constant flow of up-to-date information.
-   **API and Scripting Integrations**: Seamlessly integrates with AI models via HTTP requests and runs Python scripts for data collection and processing.
-   **Data Flow Management**: Manages the flow of data between tasks, from raw signal collection to the final email dashboard.
-   **Declarative & As-Code**: The entire workflow is defined in a single YAML file, making it transparent, versionable, and easy to manage.

##  workflow

The DSIE workflow orchestrates a series of tasks to transform raw disaster signals into an actionable intelligence dashboard.

```mermaid
graph TD
    A[Start] --> B{Scheduled Trigger};
    B --> C[Collect Disaster Signals];
    C --> D[AI Emergency Intelligence];
    D --> E[Generate Dashboard Cards];
    E --> F[Send Email Dashboard];
    F --> G[End];
```

### Detailed Workflow Steps

1.  **Scheduled Trigger**: The workflow is initiated every 15 minutes.
2.  **Collect Disaster Signals**: A Python script fetches the latest incident data from GDACS (Global Disaster Alert and Coordination System), USGS Earthquake Feeds, and ReliefWeb.
3.  **AI Emergency Intelligence**: The collected data is sent to a powerful AI model (`gpt-4o`) to be structured and analyzed. The AI generates insights on severity, impact, and recommended actions.
4.  **Generate Dashboard Cards**: A Python script processes the AI's response to create visually appealing and informative HTML cards for each incident.
5.  **Send Email Dashboard**: The generated HTML dashboard is sent as an email to a specified recipient, providing a comprehensive overview of the current disaster situation.

## 👁️ Workflow Topology

Here is the visual representation of the DSIE workflow in Kestra's topology view.

![Kestra Topology View](pics/topology.png)

## 📊 Live Execution View

The Gantt chart in Kestra provides a real-time view of the workflow's execution, showing the duration and status of each task.

![Kestra Gantt Chart](pics/gantt.png)

## 📧 Automated Intelligence Report

The end result of the workflow is a detailed emergency intelligence dashboard, delivered directly to your inbox.

![Email Dashboard](pics/email-output.png)

## 🗺️ Disaster Location Visualization

DSIE provides quick links to directly view the disaster epicenters on Google Maps for rapid contextualization.

![Location view on Google Maps](pics/location-google.png)

## ⚙️ How It Works

This workflow is built on Kestra and orchestrates a series of tasks to deliver real-time disaster intelligence.

The primary trigger for this workflow is a schedule that runs every 15 minutes. When triggered, the workflow performs the following steps:

1.  **Workflow Initialization**: Logs the start of the execution.
2.  **Data Collection**: Runs a Python script to fetch data from GDACS, USGS, and ReliefWeb.
3.  **AI Analysis**: Uses an AI model (`gpt-4o`) to analyze the disaster signals for severity, impact, and actions.
4.  **Dashboard Generation**: Generates HTML dashboard cards from the analyzed data.
5.  **Send Email**: The generated dashboard is sent to the specified recipient email address.

## 📋 Prerequisites

- A running Kestra instance.
- A GitHub Personal Access Token (PAT) for accessing GitHub Models AI interface.
- SMTP Credentials (Email ID and Password / App Password) for sending the report.

## 🛠️ Setup & Usage

1.  **Install the Flow**: Place the `dsie-disaster-intelligence-escalation.yml` file in your Kestra flows directory.
2.  **Configure Inputs**: The flow requires several inputs to be configured. You can set them in the Kestra UI when you run the flow.

### Flow Inputs

| Input ID          | Type   | Description                                                                 | Default Value        |
| ----------------- | ------ | --------------------------------------------------------------------------- | -------------------- |
| `github_pat`      | STRING | Your GitHub Personal Access Token.                                          | -                    |
| `recipient_email` | STRING | The email address to send the intelligence dashboard to.                    | -                    |
| `sender_email`    | STRING | The sender's email address (for SMTP connection).                           | -                    |
| `sender_password` | STRING | The sender's email password or App Password.                                | -                    |

### Trigger

The flow is configured to run automatically every 15 minutes. You can adjust the `cron` expression in the `triggers` section of the YAML file to change the schedule.

```yaml
triggers:
  - id: realtime_monitor
    type: io.kestra.plugin.core.trigger.Schedule
    cron: "*/15 * * * *"
    timezone: "Asia/Kolkata"
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the Apache 2.0 License. See the [LICENSE](LICENSE) file for details.
