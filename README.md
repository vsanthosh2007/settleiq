# SettleIQ — AI-Powered Global Immigration Advisor

> Find the perfect country to call home in 30 seconds.

Live at: https://settleiq-newb.onrender.com

---

## What is SettleIQ?

SettleIQ is an AI-powered immigration research tool that helps
people from any passport country find the best country to
settle in permanently. Instead of spending weeks researching
or paying Rs 50,000 to immigration consultants, users get a
complete personalized report in 30 seconds.

---

## Features

- AI settlement report analyzing 24 factors across 50+ countries
- Salary, tax, net take-home pay breakdown per country
- PR timeline and citizenship pathway
- Cost of living - rent, groceries, transport, utilities
- GPI 2026 safety ranking
- Job market demand and top hiring companies
- Visa process and requirements
- Healthcare, climate, language integration
- Political stability and war risk
- PDF download of full report
- Google Sign in with saved reports
- Token based access system
- Feedback collection

---

## Tech Stack

- Frontend: HTML, CSS, JavaScript
- Backend: Node.js, Express
- AI: Google Gemini AI
- Database: Firebase Firestore
- Auth: Firebase Authentication
- Hosting: Render

---

## Architecture

```mermaid
graph TD
    A[User Browser] --> B[Google Sign-In - Firebase Auth]
    B --> C[SettleIQ - Node.js / Express Server]
    C --> D[Razorpay - Payment Order & Verify]
    D --> E{Payment Success?}
    E -- Yes --> F[Gemini API - Generate Advisory]
    E -- No --> G[Block Report Generation]
    F --> H[jsPDF - Build PDF Report]
    H --> I[Firestore - Save Report]
    I --> J[User Downloads PDF]
```

> **AI judgment note:** Gemini is used only for advisory content generation.
> PDF rendering uses jsPDF (not AI) — a conscious choice for consistency across devices.
> Payment verification happens server-side with Razorpay signature validation before any AI call is made.

---

## License

Proprietary — All Rights Reserved. Copyright (c) 2026 Vijaya Ragavan Santhosh. See [LICENSE](./LICENSE) for full terms.
