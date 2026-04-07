# n8n WhatsApp Automation 🚀

This project automates sending WhatsApp messages using n8n, Google Sheets, and Meta WhatsApp Cloud API.

---

## 📌 Features

- Send WhatsApp messages automatically
- Supports bulk messaging from Google Sheets
- Interactive messages (image + button)
- Auto scheduling using time column
- Marks messages as sent

---

## 🛠️ Tech Stack

- n8n (Workflow automation)
- Google Sheets (Data source)
- WhatsApp Cloud API (Meta)

---

## 📂 Workflow Setup

1. Import the JSON file into n8n
2. Connect Google Sheets credentials
3. Add WhatsApp API access token
4. Set Phone Number ID
5. Run the workflow

---

## 📊 Google Sheet Format

| Name | Phone | Time | Sent |
|------|------|------|------|
| Praneeth | 91XXXXXXXXXX | 2026-04-04 10:50:00 | |

---

## ⚠️ Notes

- Phone numbers must be in format: `91XXXXXXXXXX`
- Do NOT include `+`
- Access tokens are not included for security
- Interactive messages require user session (24h rule)

---

## 🚀 Future Improvements

- Template-based bulk messaging
- CRM integration
- Dashboard UI

---

## 👨‍💻 Author

Praneeth
