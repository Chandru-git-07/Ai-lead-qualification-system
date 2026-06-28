# AI Lead Qualification & Outreach Automation

An end-to-end AI-powered lead qualification workflow built with **n8n**. The workflow captures leads from Google Forms, enriches them using AI, stores them in Airtable, and generates personalized outreach emails automatically.

---

## Project Overview

This workflow automates the lead qualification process by:

- Capturing new leads from Google Forms
- Preventing duplicate records using Airtable
- Scraping company websites with Firecrawl
- Analyzing companies using Google Gemini
- Assigning a lead score (Hot / Warm / Cold)
- Generating personalized cold email drafts
- Creating Gmail drafts for manual review

---

##  Tech Stack

- n8n
- Google Forms
- Google Sheets
- Airtable
- Firecrawl API
- Google Gemini
- Gmail API

---

##  Workflow

```text
Google Form
      │
      ▼
Google Sheets Trigger
      │
      ▼
Duplicate Check (Airtable)
      │
      ▼
IF Duplicate?
   │           │
 Yes          No
 │             │
 ▼             ▼
Stop     Website Scraping
               │
               ▼
      AI Company Analysis
               │
               ▼
      Assign Lead Status
               │
               ▼
      Create Airtable Record
               │
               ▼
      Generate AI Email Draft
               │
               ▼
      Update Airtable
               │
               ▼
      Create Gmail Draft
```

---

##  Features

- ✅ Automatic lead capture
- ✅ Duplicate detection
- ✅ Website scraping
- ✅ AI company analysis
- ✅ AI lead scoring
- ✅ Hot / Warm / Cold classification
- ✅ AI-generated personalized email drafts
- ✅ Gmail draft creation
- ✅ Airtable CRM integration

---

##  Airtable Fields

- Lead ID
- Full Name
- Company Name
- Business Email
- Phone
- Website
- Industry
- Business Model
- Company Summary
- Services
- Target Customers
- Automation Opportunities
- AI Lead Score
- AI Reason
- Lead Status
- Follow-up Status
- Email Draft

---

##  Screenshots

### n8n Workflow

_Add workflow screenshot here._

### Airtable CRM

_Add Airtable screenshot here._

### Gmail Draft

_Add Gmail draft screenshot here._

---

##  Demo

_Add your demo video or YouTube link here._

---

##  Challenges Solved

During development I solved several workflow challenges, including:

- Preventing duplicate lead creation
- Parsing structured JSON responses from Gemini
- Converting arrays into Airtable-compatible text fields
- Managing Google Sheets trigger behavior
- Mapping AI outputs into Airtable
- Automatically generating personalized outreach emails

---

##  Future Improvements

- Slack notifications
- Automatic email sending after approval
- CRM integrations (HubSpot/Salesforce)
- Follow-up automation
- Multi-agent AI workflows
- RAG-powered company knowledge retrieval

---

##  Contact

If you'd like to discuss AI automation or workflow development, feel free to connect with me.

---

##  Acknowledgements

Built using:

- n8n
- Google Gemini
- Firecrawl
- Airtable
- Google Workspace
