# Smart Home Energy Advisor Agent

An AI-powered conversational assistant built with **Langflow** and **IBM watsonx.ai (IBM Granite models)** that helps households understand their electricity consumption, estimate monthly bills, and adopt practical energy-saving habits.

## The Challenge
Rising electricity demand and energy costs make it difficult for households to see how daily habits affect power consumption. Standard monthly bills offer limited insight into appliance-level usage and peak-hour waste.

## Features & Objectives
- **Energy Consumption Analysis:** Collects and analyzes household usage patterns from smart meter readings, monthly kWh logs, and appliance schedules.
- **Personalized Energy Recommendations:** Tailors energy-saving actions to daily routines, occupancy, location, and budget.
- **Appliance Usage Insights:** Identifies top power-consuming appliances and suggests optimal operating strategies.
- **Electricity Bill Estimation:** Predicts monthly bills with transparent formula breakdowns for flat, slab/tiered, or Time-of-Use tariffs.
- **Energy Efficiency Suggestions:** Recommends peak-hour reduction, load shifting, and appliance upgrade alternatives (2–3 options per tip).

## Tech Stack
- **LLM:** IBM Granite Instruct Model (via IBM watsonx.ai)
- **Agent Framework:** Langflow (`Chat Input -> Agent -> Chat Output`)
- **APIs & Auth:** IBM Cloud IAM API Key & watsonx.ai Runtime API Endpoint
- **Memory:** Session-based conversation history (extensible with RAG/Vector Store for utility tariffs)
- **Platform:** Langflow Playground + IBM watsonx.ai Studio (Lite Plan)

## How to Run
1. Provision **watsonx.ai Studio** and **watsonx.ai Runtime** on IBM Cloud (Lite plan).
2. Create a project in watsonx.ai Studio, associate the Runtime service, and copy your **Project ID**.
3. Generate an **IBM Cloud API Key** under **Manage → Access (IAM) → API keys**.
4. Open **Langflow**, create a **Blank Flow** (or import the exported JSON flow), and add:
   - `Chat Input`
   - `Agent` (Provider: **IBM watsonx.ai**)
   - `Chat Output`
5. Configure the `Agent` node with your **API Key**, **API Endpoint**, **Project ID**, and **IBM Granite** model name.
6. Paste the 9-section **Agent Instructions** prompt into the Agent node.
7. Wire `Chat Input -> Agent.Input` and `Agent.Response -> Chat Output`, click **Run**, and test in the **Playground**.

## Prompt Design
The agent uses a structured 9-section behavioral prompt covering:
1. Interaction & conversational intake (1–2 questions per turn)
2. Step-by-step data collection & unit validation
3. Pattern analysis & decision-making
4. Structured output template (Summary, Insights, Bill Formula, Efficiency Tips)
5. Safety & ethical guardrails (no DIY high-voltage advice; disclaimer included)
6. Location- & budget-aware personalization
7. Dynamic adaptability
8. Error handling (no fabricated utility rates)
9. Engaging follow-up support

## Safety & Disclaimer
This agent provides approximate energy and bill estimates based on user-supplied data and assumptions. Always consult a licensed electrician for electrical work and your utility provider for exact billing.

## Future Enhancements
- Direct smart meter CSV/API integration
- RAG knowledge base for regional electricity board tariff slabs and star-rated appliances
- Dedicated Python calculator tool node for exact kWh and billing arithmetic
