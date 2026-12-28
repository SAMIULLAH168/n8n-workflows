# 🔧 n8n Workflows

A collection of my professional n8n automation workflows, built during my Agentic AI learning journey at AzTec College.

## 📂 Workflows

### 1. ai-agent-daily-report.json
Purpose: Automated daily AI report that fetches data, summarizes it using Google Gemini, and emails the summary.

Flow:
Schedule Trigger (daily 8 AM) → HTTP Request (fetch data from JSONPlaceholder) → AI Agent (Google Gemini + Simple Memory + HTTP Tool) → Gmail (send summary email)

Key Concepts Used:
- Schedule Trigger (automation)
- HTTP Request (data fetching)
- AI Agent with Gemini Chat Model
- Memory (Simple Memory, 10 messages)
- Tool (HTTP Request Tool for AI)
- Gmail (email delivery)

### 2. webhook-data-processor.json
Purpose: Webhook receiver that processes incoming POST data.

Flow:
Webhook (POST) → Edit Fields (extract name and message from body)

Key Concepts Used:
- Webhook Trigger (external trigger)
- Edit Fields (JSON data processing)

## 🛠️ Technologies Used

| Technology | Purpose |
| :--- | :--- |
| n8n Cloud | Workflow automation platform |
| Google Gemini | AI model (Chat Model) |
| Gmail | Email delivery |
| HTTP Request | API integration |
| Webhook | External trigger |

## 📖 Setup Instructions

1. n8n Cloud par account banayein (free trial)
2. Credentials connect karein: Google Gemini API key, Gmail OAuth2
3. Workflow JSON files import karein: n8n mein "Import from File" se JSON import karein
4. Workflow Execute karein ya Publish karein

## ⚠️ Security Notes

- Credential IDs aur instance IDs ko scrub kar diya gaya hai (YOUR_INSTANCE_ID)
- Asal credentials .env ya n8n credentials mein secure hain
- Production mein webhook paths ko regenerate karein

## 🚀 Future Workflows

- [ ] Error Handling workflow
- [ ] MongoDB integration
- [ ] Multi-agent workflow
- [ ] n8n + FastAPI integration

Built with ❤️ for Agentic AI Learning