# 📈 Automated Lead Response & Nurturing Pipeline
### 🌟 Overview
A high-velocity lead capture system designed to bridge the gap between form submission and initial contact. By automating the logging and filtering of new leads, this workflow ensures that high-value prospects receive an immediate, personalized response.

### 🛠️ Technical Architecture
- **Synchronous Logging:** Every form entry is immediately appended to a master database in Google Sheets for real-time tracking.

- **Deterministic Qualification:** Implemented an "If" gate to evaluate lead metadata (e.g., budget, company size) before triggering communication.

- **A/B Response Logic:** Routes leads into different nurturing sequences based on their qualification score.

### ⚙️ Tech stack
- **Primary Engine:** n8n (self hosted)
- **Data & storage:** Google sheets
- **Communication:** Gmail / Forms
