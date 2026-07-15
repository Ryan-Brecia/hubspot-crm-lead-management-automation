# 🚀 Project 4 – HubSpot CRM Lead Management Automation

## 📌 Overview

This project demonstrates how to automate lead management in HubSpot CRM using n8n. The workflow creates or updates a contact, creates a company, and creates a deal automatically from sample lead data.

This project simulates a real-world CRM automation process commonly used by sales and marketing teams.

---

## ⚡ Features

- Create or Update HubSpot Contact
- Create HubSpot Company
- Create HubSpot Deal
- Automated lead data mapping
- Built using n8n and HubSpot

---

## 🛠 Tech Stack

- n8n (Self-Hosted)
- HubSpot CRM
- HubSpot Developer Account
- Service Key Authentication

---

## 📋 Workflow

```text
Manual Trigger
        │
        ▼
Sample Lead (Set)
   ├──────────────► Create or Update Contact
   ├──────────────► Create Company
   └──────────────► Create Deal
```

---

## 📷 Screenshots

### Workflow

![Workflow](screenshots/01-n8n-workflow.png)

---

### HubSpot Contacts

![Contacts](screenshots/02-hubspot-contacts.png)

---

### HubSpot Companies

![Companies](screenshots/03-hubspot-companies.png)

---

### HubSpot Deals

![Deals](screenshots/04-hubspot-deals.png)

---

### Successful Execution

![Execution](screenshots/05-successful-execution.png)

---

## 📂 Sample Lead Data

| Field | Value |
|--------|-------|
| First Name | John |
| Last Name | Smith |
| Email | john.smith@mail.com |
| Phone | +15551234567 |
| Company | ABC Roofing |
| Deal Name | Google Ads Management |
| Amount | 3500 |

---

## 🎯 Learning Outcomes

- Connected n8n to HubSpot CRM
- Configured HubSpot Service Key authentication
- Created and updated CRM records automatically
- Built a reusable CRM automation workflow
- Learned HubSpot property mapping in n8n

---

## 📈 Future Improvements

- Replace Manual Trigger with Webhook
- Connect a lead capture form
- Prevent duplicate companies
- Associate Contacts, Companies, and Deals
- Add AI lead qualification and scoring
- Send email notifications

---

## 👨‍💻 Author

**Ryan S. Brecia**

Aspiring AI Automation Specialist focused on n8n, HubSpot, GoHighLevel, and AI-powered business automation.

GitHub:
https://github.com/Ryan-Brecia