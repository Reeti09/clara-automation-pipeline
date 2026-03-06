# Clara AI: Onboarding Automation Pipeline

## Project Overview
This project demonstrates an automated pipeline that converts unstructured sales and onboarding conversations into structured, deployable AI voice agent configurations. It simulates the "Clara Journey" from a conceptual demo to operational precision.

## Architecture & Data Flow
The system follows a **Human-in-the-Loop (HITL) Orchestration** model to maintain 100% accuracy while staying within the **Zero-Cost** constraint.

[Image of a sequence diagram for an AI agent onboarding pipeline]

1.  **Ingestion**: Transcripts/Audio files are normalized and assigned an `account_id`.
2.  **Pipeline A (Extraction)**: An LLM (Free Tier) extracts directional data into the `clara_schema.json` template to create a **v1 Preliminary Agent**.
3.  **Pipeline B (Modification)**: Onboarding data is merged with v1. The system applies overrides (e.g., actual phone numbers and pricing) to generate a **v2 Production-Ready Spec**.
4.  **Deployment**: The final System Prompt is generated for manual import into the Retell UI.

## Project Structure
```text
CLARA/
├── clara_schema.json           # Master template for all accounts
├── README.md                   # System documentation
├── workflows/
│   └── extraction_logic.txt    # Documentation of LLM prompts used
└── outputs/
    └── accounts/
        └── bens_electrical/    # Case Study: Ben's Electrical Solutions
            ├── v1_account_memo.json    # Initial draft (Demo stage)
            ├── v2_account_memo.json    # Final config (Onboarding stage)
            ├── v2_retell_spec.json     # Deployable prompt & settings
            └── changelog.md            # Versioned diff (v1 -> v2)

## 🚀 Demo Video
**Watch the Zero-Cost Automation Pipeline Walkthrough here:**
[https://www.loom.com/share/bb954faeb7e940d0a53cd92e335ab28b](https://www.loom.com/share/bb954faeb7e940d0a53cd92e335ab28b)