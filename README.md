# n8n Automation Portfolio

Sample n8n workflows by **Faisal Shahzad Naeem**. Each project is a ready-to-import JSON file. Download it, import it into n8n, connect your own accounts and customize it for your business.

> All projects here are **sample / demo projects**.

## Projects

| No. | Project | What it does | Tools | File |
|---|---|---|---|---|
| 03 | AI-Powered Task Priority & Deadline Reminder Automation | Watches a Google Sheet for new tasks and emails the right reminder based on task priority and deadline | n8n, Google Sheets, Gmail | [03-task-priority-reminder.json](03-task-priority-reminder.json) |
| 04 | Employee Email Notification & Batch Processing Automation | Reads employees from Google Sheets and sends personalised emails in small batches with a wait step to avoid sending limits | n8n, Google Sheets, Gmail | [04-employee-email-batch-processing.json](04-employee-email-batch-processing.json) |
| 05 | Automated Price Validation & Update Notification Workflow | Cleans raw price data, validates it, saves it to Google Sheets, emails the update and sends a completion confirmation | n8n, Google Sheets, Gmail, JavaScript | [05-price-validation-update-notification.json](05-price-validation-update-notification.json) |
| 06 | Contract Signing & Automated Client Onboarding Workflow | Receives a contract-signed event by webhook, emails the client, updates Google Sheets and alerts the team on Slack | n8n, Webhook, Gmail, Google Sheets, Slack | [06-contract-signing-client-onboarding.json](06-contract-signing-client-onboarding.json) |
| 07 | AI-Powered Task Priority & Deadline Notification Automation | Watches a Google Sheet for new tasks and sends a deadline email based on priority: high, medium or low | n8n, Google Sheets, Gmail | [07-task-priority-deadline-notification.json](07-task-priority-deadline-notification.json) |
| 08 | AI-Powered Weather Intelligence & Business Alert Automation | Fetches live weather data, logs it to Google Sheets, sends alerts for rain, heat, cold, wind, UV and humidity, then uses an AI agent to write a business recommendation report | n8n, WeatherAPI, Groq AI Agent, Gmail, Google Sheets | [08-ai-weather-intelligence-business-alerts.json](08-ai-weather-intelligence-business-alerts.json) |
| 09 | Employee Email Batch Notification & Processing Automation | Reads employees from Google Sheets, sends personalised emails in small batches with a wait step, then summarizes the run and sends a completion report | n8n, Google Sheets, Gmail | [09-employee-email-batch-summary-report.json](09-employee-email-batch-summary-report.json) |
| 10 | AI-Powered Multi-Gmail Email Response Automation | Reads incoming emails from multiple Gmail accounts, uses an AI agent to write a professional reply and sends it back to the sender automatically | n8n, Gmail, Groq AI Agent | [10-ai-multi-gmail-email-auto-reply.json](10-ai-multi-gmail-email-auto-reply.json) |
| 11 | AI-Powered Email Classification & Automated Response System | Reads new Gmail emails, uses an AI text classifier to sort them into categories such as orders, jobs, complaints, payments, refunds and support, sends an automatic reply, marks the email as read and adds a label | n8n, Gmail, Groq AI, Text Classifier | [11-ai-email-classification-auto-response.json](11-ai-email-classification-auto-response.json) |
| 12 | AI-Powered Multi-Gmail Email Auto-Reply & Management Automation | Monitors three Gmail accounts at once, uses an AI agent to write a professional reply to each new email, marks the message as read and adds a label to keep every inbox organised | n8n, Gmail, Groq AI Agent | [12-ai-multi-gmail-auto-reply-management.json](12-ai-multi-gmail-auto-reply-management.json) |
| 13 | AI-Powered Intelligent Email Triage & Auto-Reply Automation | Reads each new Gmail email, uses an AI agent to detect job or personally important messages, and sends a professional automatic reply only to the rest | n8n, Gmail, Groq AI Agent | [13-ai-intelligent-email-triage-auto-reply.json](13-ai-intelligent-email-triage-auto-reply.json) |
| 14 | Google Maps Business Lead Data Automation | Fetches a Google Maps search results page for a business type and city, removes duplicates, limits the batch, and saves the collected data into Google Sheets | n8n, HTTP Request, JavaScript, Google Sheets | [14-google-maps-business-lead-data-automation.json](14-google-maps-business-lead-data-automation.json) |
| 15 | AI Lead Qualification & Routing System | Receives leads through a webhook, validates them, syncs contacts and deals in HubSpot, scores leads with an AI chain, alerts the sales team on Slack, emails leads, logs them to Google Sheets, and sends a daily lead report | n8n, HubSpot, OpenAI, Slack, Gmail, Google Sheets | [15-ai-lead-qualification-routing-system.json](15-ai-lead-qualification-routing-system.json) |
| 16 | AI Email Triage & Auto-Reply System | Watches incoming Gmail messages, skips newsletters and no-reply senders, classifies each email with AI, creates HubSpot contacts, drafts sales and support replies in Gmail, forwards billing emails, alerts the team on Slack, logs everything to Google Sheets, and sends a daily summary | n8n, Gmail, OpenAI, HubSpot, Slack, Google Sheets | [16-ai-email-triage-auto-reply-system.json](16-ai-email-triage-auto-reply-system.json) |
| 17 | AI Email Triage — Error Handling & Alerts | Catches failures from the email triage workflow with an Error Trigger and sends an alert to Slack with the workflow name and error message | n8n, Slack | [17-ai-email-triage-error-handling-alerts.json](17-ai-email-triage-error-handling-alerts.json) |
| 18 | AI Customer Support & Lead Capture Chatbot | Receives customer messages on Telegram, answers them with an AI support agent that has memory and an FAQ lookup in Google Sheets, saves leads in HubSpot, alerts the team on Slack for human handoff, logs conversations, and emails a weekly AI-generated report | n8n, Telegram, OpenRouter, OpenAI, HubSpot, Slack, Google Sheets, Gmail | [18-ai-customer-support-lead-capture-chatbot.json](18-ai-customer-support-lead-capture-chatbot.json) |
| 19 | AI Agent with Human Approval | Receives a request through a webhook, drafts an email with an AI agent, looks up the contact in HubSpot, asks a human for approval on Slack before sending, and logs the approval activity in Google Sheets | n8n, OpenRouter, OpenAI, HubSpot, Slack, Gmail, Google Sheets | [19-ai-agent-with-human-approval.json](19-ai-agent-with-human-approval.json) |
| 20 | AI-Powered Sales Lead Qualification & CRM Automation Agent | Reads each new Gmail message, uses an AI agent to extract lead details and rate the lead as Hot or not, creates the contact in HubSpot, sends a follow-up email, creates a Google Calendar event, and sends a separate sales follow-up for Hot leads | n8n, Gmail, Groq AI Agent, HubSpot API, Google Calendar | [20-ai-sales-lead-qualification-crm-automation-agent.json](20-ai-sales-lead-qualification-crm-automation-agent.json) |
| 21 | AI Social Media Post Generator | Takes a topic, platform and post type from a web form, writes the post text with an AI agent, generates an image with an AI image API, and is set up to upload the media and publish the post through Blotato | n8n, Form Trigger, OpenRouter, OpenAI, Kie AI, Blotato | [21-ai-social-media-post-generator.json](21-ai-social-media-post-generator.json) |
| 22 | AI-Powered Gmail Email Response & Opportunity Tracking Automation Agent | Runs on a schedule, checks Gmail messages against a tracking sheet, uses an AI agent to write a reply, sends it, marks the email as read, applies labels, and logs the email details in a Google Sheets opportunity tracker | n8n, Gmail, OpenRouter AI Agent, Google Sheets | [22-ai-gmail-email-response-opportunity-tracking-agent.json](22-ai-gmail-email-response-opportunity-tracking-agent.json) |
| 23 | AI-Powered WhatsApp Customer Support & Auto-Reply Agent | Receives incoming WhatsApp messages, passes them to an AI agent to write a support reply, and sends the reply back through WhatsApp | n8n, WhatsApp Business, Groq AI Agent | [23-ai-whatsapp-customer-support-auto-reply-agent.json](23-ai-whatsapp-customer-support-auto-reply-agent.json) |
| 24 | AI-Powered E-commerce Email Support Automation | Watches unread Gmail messages, classifies each one with AI as an order or support request, and uses an AI support agent with memory, an orders sheet and a refund policy document to reply, mark the email as read and apply a label | n8n, Gmail, Groq AI Agent, Google Sheets, Google Docs | [24-ai-ecommerce-email-support-automation.json](24-ai-ecommerce-email-support-automation.json) |
| 25 | Autonomous Weekly Team Retrospective & Sentiment Analyzer | Receives weekly team feedback through a secured webhook, scores sentiment, burnout and attrition risk with an AI agent, posts a report to Slack, routes high-risk cases to human approval and logs every run | n8n, Groq (GPT-OSS 120B), Slack, Postgres, Webhook | [25-autonomous-weekly-team-retrospective-sentiment-analyzer.json](25-autonomous-weekly-team-retrospective-sentiment-analyzer.json) |
| 26 | Self-Learning FAQ Bot with Missing Knowledge Gap Alerts | Receives chat messages through a secured webhook, answers from an FAQ table with an AI agent with memory, routes high-risk or $10k+ deals to human approval in Slack, and asks an expert in Slack about unanswered questions and saves the answer to the knowledge base | n8n, Groq (Llama 3.3 70B), Slack, Postgres, Webhook, Data Table | [26-self-learning-faq-bot-missing-knowledge-gap-alerts.json](26-self-learning-faq-bot-missing-knowledge-gap-alerts.json) |

**Notes**
- Token usage is estimated from text length, because the agent doesn't report Groq's real token counts.
- The approval and expert-answer waits run after the sender has had their 202/200 reply. The approved answer goes to your team in Slack, not back to the sender automatically.

**Notes**
- Token usage is estimated from text length, because the agent doesn't report Groq's real token counts.
- The approval and expert-answer waits run after the sender has had their 202/200 reply. The approved answer goes to your team in Slack, not back to the sender automatically.
## Workflow Screenshots

### 03 - Task Priority & Deadline Reminder

<img width="1280" height="769" alt="Task priority workflow" src="https://github.com/user-attachments/assets/a690233c-a989-41b5-bd15-cfbfa8ca0949" />

### 04 - Employee Email Batch Processing

<img width="1280" height="769" alt="Employee email batch processing workflow" src="https://github.com/user-attachments/assets/d3cdeb23-c99b-4ee4-9750-5401f4e3f656" />

### 05 - Price Validation & Update Notification

<img width="1280" height="769" alt="Price validation workflow" src="https://github.com/user-attachments/assets/aa8ffa41-993b-4d48-a785-fe507e866d50" />

### 06 - Contract Signing & Client Onboarding

<img width="1280" height="769" alt="Contract signing workflow" src="https://github.com/user-attachments/assets/61683df2-dfc2-419f-8e60-54cd2606c521" />

### 07 - Task Priority & Deadline Notification

<img width="1280" height="769" alt="Task priority deadline notification workflow" src="https://github.com/user-attachments/assets/9b03d2af-0e3c-4a5a-aee5-701dba5ed0a0" />

### 08 - AI Weather Intelligence & Business Alerts

<img width="1280" height="769" alt="AI weather intelligence workflow" src="https://github.com/user-attachments/assets/eefbcaeb-6767-4693-9ef4-6500928920e6" />

### 09 - Employee Email Batch Summary Report

<img width="1280" height="769" alt="Employee email batch summary report workflow" src="https://github.com/user-attachments/assets/d8ffb57e-32ba-43ee-8b76-c1e31b5d991f" />

### 10 - AI Multi-Gmail Email Auto Reply

<img width="1280" height="769" alt="AI multi Gmail email auto reply workflow" src="https://github.com/user-attachments/assets/10f8df00-577d-44dc-89df-02d75b15588a" />

### 11 - AI Email Classification & Auto Response
<img width="1280" height="769" alt="Untitled design (8)" src="https://github.com/user-attachments/assets/4b75ec5e-02de-429d-93ac-6f362dff56e9" />
### 12 - AI Multi-Gmail Auto Reply & Management
<img width="1280" height="769" alt="Untitled design (9)" src="https://github.com/user-attachments/assets/542e14ae-f376-4cc5-9674-e38fbf0eaa48" />
### 13 - AI Intelligent Email Triage & Auto Reply
<img width="1280" height="769" alt="Untitled design (10)" src="https://github.com/user-attachments/assets/9ced59b4-30f5-477e-b83b-7d7293e368c6" />
### 14 - Google Maps Business Lead Data Automation
<img width="1280" height="769" alt="Untitled design (11)" src="https://github.com/user-attachments/assets/9fe23a15-6c20-483e-9186-6dd30378d52b" />
### 15 - AI Lead Qualification & Routing System
<img width="1280" height="769" alt="Untitled design (12)" src="https://github.com/user-attachments/assets/43a08e9a-79b2-4472-83ee-b570b0549b9c" />
### 16 - AI Email Triage & Auto-Reply System
<img width="1280" height="769" alt="Untitled design (13)" src="https://github.com/user-attachments/assets/fe41fce0-68bd-47a0-bc60-0edac891558b" />
### 17 - AI Email Triage — Error Handling & Alerts
<img width="1280" height="769" alt="Untitled design (14)" src="https://github.com/user-attachments/assets/70a26c3c-e605-4764-bafc-4a8c51e14e8c" />
### 18 - AI Customer Support & Lead Capture Chatbot
<img width="1280" height="769" alt="Untitled design (15)" src="https://github.com/user-attachments/assets/4ea998b5-f7ed-47c4-850f-0faac52a6460" />
### 19 - AI Agent with Human Approval
<img width="1280" height="769" alt="Untitled design (16)" src="https://github.com/user-attachments/assets/2e775fc0-9f41-4978-aa03-6f14cc3d9fba" />
### 20 - AI-Powered Sales Lead Qualification & CRM Automation Agent
<img width="1280" height="769" alt="Untitled design (17)" src="https://github.com/user-attachments/assets/16a298da-b65e-49fa-bf30-70e617d05387" />
### 21 - AI Social Media Post Generator
<img width="1280" height="769" alt="Untitled design (18)" src="https://github.com/user-attachments/assets/0267bd76-bf1f-4f3c-a478-0de1b5afea15" />
### 22 - AI-Powered Gmail Email Response & Opportunity Tracking Automation Agent
<img width="1280" height="769" alt="Untitled design (19)" src="https://github.com/user-attachments/assets/1fc26d41-5123-45bb-aa8f-8182a65b68e6" />
### 23 - AI-Powered WhatsApp Customer Support & Auto-Reply Agent
<img width="1280" height="769" alt="Untitled design (20)" src="https://github.com/user-attachments/assets/8a0adb63-daf7-416b-9f73-cf1f3f3bcfcf" />
### 24 - AI-Powered E-commerce Email Support Automation
<img width="1280" height="769" alt="Untitled design (21)" src="https://github.com/user-attachments/assets/f969b6a0-b841-4468-ac06-080cfcadda18" />
### 25 - Autonomous Weekly Team Retrospective & Sentiment Analyzer
<img width="1917" height="950" alt="Screenshot 2026-10-18 044931" src="https://github.com/user-attachments/assets/78079d03-6c38-40a6-a9b4-8f92f51aa008" />
26-self-learning-faq-bot-missing-knowledge-gap-alerts.png
<img width="1920" height="957" alt="Screenshot 2026-10-18 053636" src="https://github.com/user-attachments/assets/10d39eaf-4453-4960-84de-e37ee3776e71" />

![AI email classification and auto response workflow](11-ai-email-classification-auto-response.png)

## How to use a workflow

1. Download the `.json` file.
2. In n8n, click the **⋯** menu, then **Import from file**.
3. Connect your own Google Sheets and Gmail credentials.
4. Replace `YOUR_SHEET_ID` with the ID of your own Google Sheet.
5. For the weather and AI email workflows, add your own WeatherAPI key and Groq API key.
6. For workflow 11, replace `YOUR_LABEL_ID` with the ID of your own Gmail label.
7. Test the email auto-reply workflows (10 and 11) with a test Gmail account before connecting a real inbox.
8. Test it, then activate.

## Contact

Available for n8n and AI automation work on Fiverr, Upwork, Freelancer, Guru and PeoplePerHour.
