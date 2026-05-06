# Veronica_Job_Scraping_Agent
# 🚀 Job Application AI System (n8n Workflow)
<img width="1232" height="584" alt="SC_Veronica_Job_Scaping_Agent" src="https://github.com/user-attachments/assets/fd2fe71e-f5ea-4549-90e2-1aa897c9f42f" />

## 📌 Overview
This project is an automated AI-powered job application system built using n8n.
<img width="1224" height="816" alt="Workflow" src="https://github.com/user-attachments/assets/09ae3e52-31d8-4228-b3a9-ce56e574a664" />

It performs:
- Job scraping from URLs
- Resume-job relevance checking using AI
- Automatic resume customization
- Google Docs resume generation
- Job tracking in Google Sheets

---

## 🧠 Workflow Architecture

---

## ⚙️ Nodes Breakdown

### 1. Trigger
- Node: Manual Trigger
- Starts workflow execution

---

### 2. Job Search URL
- Input node for job listing URL
- Supports LinkedIn / Naukri / Indeed

---

### 3. Scrape Jobs
- Extracts job data using Apify / HTTP Request

#### Output Example:
``json
{
  "title": "",
  "company": "",
  "description": ""
}
### 🔷 High-Level Flow


### 4. Loop Over Items
Iterates through each job listing

### 5. Get Resume
Fetches base resume from Google Docs

## 6. Check Relevance (AI)
Evaluates job fit using LLM
Output:
{
  "relevant": true
}

## 7. Filter Node
Condition:
relevant == true

## 8. Customized Resume (AI)
Generates tailored resume for each job

## 9. Markdown Node
Converts AI output to structured format

## 10. Create Resume (Google Docs)
Creates a new document

## 11. Add Resume Text (⚠️ Critical Node)
❌ Problem:
This credential is configured to prevent use within an HTTP Request node
✅ Fix:
DO NOT use HTTP Request node
Use Google Docs Node → Append Text
12. Append Row in Sheet
Logs job application in Google Sheets

---

If you want, next step I’d strongly suggest (and I’ll push you here a bit):

👉 Turn this into a **real GitHub project with:**
- workflow JSON file  
- screenshots  
- demo GIF  

Right now it’s good — but not “hire-worthy” yet. I can help you upgrade it to that level.

Author
Shubham Kakde
