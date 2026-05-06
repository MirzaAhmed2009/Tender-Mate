# TenderMate Pro v3

**AI-Powered Tender Submission Automation for Pakistani Businesses**

[![License](https://img.shields.io/badge/license-Proprietary-red.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg)]()

---

## 🎯 What is TenderMate Pro?

TenderMate Pro is a **Windows desktop application** (with macOS/Linux compatibility) that automates the entire tender submission process using **Claude AI**. 

**Paste a tender notice → AI builds a structured checklist → validate documents → auto-arrange → export a professional merged PDF in minutes.**

### 💰 Sell It As-Is or White-Label

This is a complete, production-ready software product you can:
- **Sell directly to businesses** (700 PKR/month or custom pricing)
- **White-label** under your own brand
- **Bundle with consulting services**
- **Deploy for government contractors, construction firms, IT vendors**

| Plan | Duration | Price |
|------|----------|-------|
| 🆓 Free Trial | 24 hours | Free (WhatsApp OTP) |
| 💼 Monthly | 30 days | 700 PKR/month |
| 📦 Custom | Flexible | You set the price |

---

## ✨ Key Features

### 🤖 AI-Powered Automation
- **Requirement Parser** — Paste raw tender text; Claude extracts every document requirement into a structured checklist
- **Smart Validation** — AI matches each PDF to its requirement and flags compliance issues (missing dates, wrong format, expired certs)
- **Auto-Arrangement** — AI orders documents per tender submission rules automatically
- **Cover Letter Generation** — AI writes formal cover letter text for your letterhead

### 📝 Visual Letterhead Editor
- Drag-and-drop text boxes over your company letterhead
- Rich text formatting (bold, italic, font size, color, alignment)
- Add signature images
- Export as standalone PDF or merge with tender package

### 🔒 Enterprise-Grade Security
- **AES-256 encrypted vault** (PBKDF2-SHA256 with 480,000 iterations + Fernet)
- **Machine-bound licenses** — no key sharing
- **HMAC-signed license files** — tamper-evident
- **Session tokens** — "Remember Me" without storing plaintext passwords

### 📱 Licensing System
- **WhatsApp OTP trials** — 24-hour free access gated by phone verification
- **Server-side license management** — Flask admin panel with key generation, revocation, and analytics
- **Brute-force protection** — login rate limiting and IP lockout

---

## 📸 Screenshots

*(Add screenshots of your app here — dashboard, tender wizard, letterhead editor, admin panel)*

---

## 🚀 Quick Start (Selling to Clients)

### Option 1: Give Clients the Pre-Built .exe

```bash
# Build a single .exe file
python installer.py

# Output: dist/TenderMatePro.exe
# Send this file to your clients along with config.json
```

### Option 2: Run from Source

```bash
git clone https://github.com/your-username/tendermate-pro.git
cd tendermate-pro
pip install -r requirements.txt
python main.py
```

### Anthropic API Key (Required for AI)

Create `config.json` in the app folder:

```json
{
  "anthropic_api_key": "sk-ant-your-claude-api-key-here"
}
```

Or set as environment variable:

```bash
# Windows
set ANTHROPIC_API_KEY=sk-ant-...

# macOS/Linux
export ANTHROPIC_API_KEY=sk-ant-...
```

Your clients need their own Anthropic API key (they pay Anthropic directly for AI usage — you don't pay for their API calls).

---

## 🖥️ License Server Setup

The license server handles trial OTPs and key activation. Deploy it on a VPS (DigitalOcean, Linode, etc.):

```bash
pip install flask

# Set environment variables
export ADMIN_PASSWORD="your-strong-admin-password"
export SERVER_SECRET="your-hmac-signing-secret"
export SESSION_SECRET="your-flask-session-secret"

# Optional: Twilio for real WhatsApp OTPs
export TWILIO_SID="ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
export TWILIO_TOKEN="your-auth-token"
export TWILIO_FROM="whatsapp:+14155238886"

python server.py
```

### Admin Dashboard

Visit `http://your-server-ip:5000/admin` (Under development)

**Features:**
- 📊 Real-time stats (active keys, expiring, revenue)
- 🔑 Generate license keys with custom duration and pricing
- 📱 View trial registrations and grant manual trials
- 🔒 Revoke keys, extend expiry, add notes
- 📥 Export all keys to CSV

> **Without Twilio:** Server runs in dev mode and logs OTPs to console (useful for testing).

Update `SERVER_URL` in `license.py` to your deployed server URL.

---

## 💰 Business Model & Pricing Strategy

### Revenue Streams

| Method | Details |
|--------|---------|
| **Monthly Subscriptions** | 700 PKR/month (default, customizable) |
| **Quarterly/Yearly** | Bundle discounts (e.g., 1800 PKR/quarter, 6000 PKR/year) |
| **White-Label Licensing** | Sell to agencies who rebrand for their clients |
| **Setup & Training** | Charge for onboarding calls and document setup |
| **Custom Features** | Add client-specific integrations for additional fees |

### Your Costs

| Item | Cost |
|------|------|
| VPS for license server | ~$5-10/month (DigitalOcean, Linode) |
| Twilio WhatsApp API | ~$0.005/OTP (or free in dev mode) |
| Anthropic API | **Paid by your clients** (they use their own key) |

**Your server costs are ~$10/month regardless of how many clients you have.**

### Sales Pitch for Clients

> "Stop spending 3-4 hours manually preparing tender documents. TenderMate Pro does it in 10 minutes with AI. At 700 PKR/month, it pays for itself with a single successful tender submission."

---

## 📁 Project Structure

```
TenderMatePro/
├── main.py                  # Application entry point + GUI
├── database.py              # AES-256 encrypted vault
├── ai_engine.py             # Claude AI integration
├── pdf_tools.py             # PDF merge, cover page generation
├── letterhead_editor.py     # Visual drag-and-drop editor
├── license.py               # Client-side license system
├── server.py                # License server (deploy separately)
├── installer.py             # Build .exe with PyInstaller
├── requirements.txt         # Python dependencies
├── config.json              # API key (create this — not committed)
└── README.md                # This documentation
```

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| **Desktop App** | Python, PyQt6 (GUI), PyMuPDF (PDF), ReportLab (PDF gen) |
| **AI** | Anthropic Claude (Sonnet 4) |
| **Security** | cryptography (Fernet AES-256, PBKDF2), HMAC |
| **License Server** | Flask, SQLite, Twilio (WhatsApp OTP) |
| **Build** | PyInstaller (single .exe) |

---

## 📋 Requirements

```
Python 3.10+
PyQt6 >= 6.6.0
PyMuPDF >= 1.24.0
ReportLab >= 4.1.0
cryptography >= 42.0.0
requests >= 2.31.0
Pillow >= 10.0.0
```

See `requirements.txt` for complete list.

---

## 🔒 Security Notes

- **Vault encryption**: PBKDF2-SHA256 (480,000 iterations) + Fernet (AES-128-CBC + HMAC-SHA256)
- **Session tokens**: Machine-bound, encrypted with hardware fingerprint
- **License files**: HMAC-signed to prevent tampering
- **Admin panel**: CSRF protection, brute-force lockout (5 attempts / 15 min), security headers
- **Passwords**: Never stored in plaintext — only salted hashes or encrypted tokens

---

## 📞 Support & Customization

Need help or want custom features?

- **Email**: ahmedisbest042@gmail.com
- **WhatsApp**: +92-303-4101840
- **GitHub Issues**: [Create an issue](https://github.com/your-username/tendermate-pro/issues)

### Custom Development Services
- White-label rebranding
- Custom integrations (accounting software, government portals)
- Additional document formats
- Multi-language support (Urdu interface)

---

## 📄 License

This software is **proprietary**. Purchase a license to use. See `LICENSE` for details.

---

**Made with ❤️ for Pakistani businesses. Win more tenders, faster.**
