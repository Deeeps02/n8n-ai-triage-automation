 AI Inbox Triage Automation



An AI-powered inbox triage workflow built using \*\*n8n\*\* to streamline the process of analyzing and organizing incoming messages.



 Overview



AI Inbox Triage Automation demonstrates how workflow automation and AI can help reduce manual inbox management and make message handling more efficient.



 Project Goals



\- Reduce repetitive manual inbox management.

\- Use AI-assisted analysis to support message triage.

\- Improve consistency in handling incoming messages.

\- Demonstrate practical AI workflow automation using n8n.



 Tech Stack



\- Workflow Automation: n8n

\- AI Integration: Configured AI service

\- Workflow Format:JSON



Project Structure



```text

n8n-ai-triage-automation/

│

├── workflows/

│   └── Zero-Inbox Ai triage (1).json

│

├── .gitignore

└── README.md

```


Getting Started



1\. Install or access an n8n instance.

2\. Download the workflow JSON from this repository.

3\. Open n8n and import the workflow.

4\. Configure the required integrations and credentials.

5\. Review the workflow settings before activating it.

6\. Test with sample messages.



 Security



\- Credentials should be configured securely within n8n.

\- Never commit API keys, passwords, or access tokens.

\- Use test data when demonstrating the workflow.



 Learning Outcomes



\- Practical experience with n8n workflow automation.

\- Understanding AI-assisted automation concepts.

\- Workflow design, integration, and testing.

\- Version control using Git and GitHub.



 Author



Deepthi S



GitHub: \[Deeeps02](https://github.com/Deeeps02)



\---



\*Built as a practical AI and workflow automation project.\*


Workflow Screenshot

![AI Inbox Triage Workflow](screenshots/ai-inbox-triage.png)

System Architecture

```mermaid
flowchart TD
    A["Gmail Trigger"] --> B["AI Text Classifier"]
    G["Gemini Chat Model"] -.-> B
    B --> C["Customer Support"]
    B --> D["Finance / Billing"]
    B --> E["High Priority"]
    B --> F["Promotion"]
    C --> C1["Apply Gmail Label"]
    C1 --> C2["AI Agent"]
    C2 --> C3["Reply to Email"]
    D --> D1["Apply Gmail Label"]
    D1 --> D2["Send Message"]
    E --> E1["Apply Gmail Label"]
    E1 --> E2["AI Agent"]
    E2 --> E3["Create Draft"]
    F --> F1["Apply Gmail Label"]
    F1 --> F2["Mark Email as Read"]
    M["Gemini Chat Model"] -.-> C2
    M -.-> E2
```
