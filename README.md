# Dwadie — AI B2B Signal Engine 🚀

![Dwadie Architecture](screenshots/architecture.png)

Dwadie is an AI-powered B2B intelligence engine that discovers business opportunities, identifies buying signals, researches decision makers, and generates personalized outreach automatically.

---

# Problem

Sales teams and agencies spend hours manually:

- Searching for potential clients
- Monitoring business news
- Identifying companies that may need their services
- Finding decision makers
- Writing personalized outreach

Important business events such as funding rounds, expansion, hiring, and company milestones often represent opportunities — but they are difficult to track manually.

---

# Solution

Dwadie automates the prospecting process by turning business signals into sales-ready opportunities.

The system:

1. Monitors business signals
2. Uses AI to identify buying opportunities
3. Scores potential leads
4. Extracts company intelligence
5. Finds relevant decision makers
6. Generates personalized outreach
7. Stores qualified leads and sends notifications

---

# Workflow Architecture

![Dwadie Workflow](screenshots/architecture.png)

The pipeline follows:
Business Signal Discovery
↓
AI Buying Signal Analysis
↓
Lead Qualification
↓
Company Enrichment
↓
Decision Maker Research
↓
Personalized Outreach
↓
CRM Storage + Notifications


---

# How Dwadie Works

## 1. AI Buying Signal Detection 🧠

![Signal Analysis](screenshots/signal-analysis.png)

Dwadie analyzes business events and determines whether they represent potential opportunities.

The AI identifies:

- Signal type
- Business opportunity
- Reasoning
- Lead score

Example signals:

- Funding rounds
- Expansion announcements
- Growth milestones
- Company achievements

---

## 2. Company & Decision Maker Intelligence 🎯

![Enrichment](screenshots/enrichment-outreach.png)

After identifying a strong opportunity, Dwadie enriches the lead by extracting:

- Company name
- Industry
- Location
- Relevant decision makers

Target roles include:

- Founder
- CEO
- Head of Sales
- Operations leaders

---

## 3. Personalized Outreach Generation ✉️

Dwadie creates outreach based on:

- Company context
- Recent business event
- Identified opportunity
- Decision maker role

Outputs:

- Email subject
- Personalized email
- LinkedIn message

---

# Lead Delivery

![Final Output](screenshots/final-output.png)

Qualified opportunities are delivered through:

## Google Sheets CRM

Stores:

- Company details
- Buying signals
- Lead score
- Decision maker information
- Outreach messages

## Telegram Alerts

Provides instant notifications when new opportunities are generated.

---

# Technology Stack

## Automation

- n8n

## AI

- Google Gemini
- Large Language Models

## Data Sources

- RSS feeds
- Web research APIs

## Storage

- Google Sheets

## Notifications

- Telegram Bot API

---

# Architecture Pattern

Dwadie follows an AI enrichment pipeline:
Raw Business Data
↓
AI Analysis
↓
Lead Qualification
↓
Data Enrichment
↓
Decision Intelligence
↓
Automated Action


---

# Future Improvements

Potential improvements:

- CRM integrations (HubSpot, Salesforce, Kommo)
- Automated email sending
- LinkedIn enrichment
- More business signal sources
- Human approval workflows
- Advanced lead scoring models

---

# Built With

Built using:

**n8n + AI + Automation**

A portfolio project demonstrating how AI agents can automate sales intelligence and business development workflows.
