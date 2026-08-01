# Build Log – QuickMove Ops AI Tracker

## StampMyVisa AI Ops Engineer Assignment

**Candidate:** Shirish Singh

**Project:** QuickMove Ops – AI Relocation Tracker

---

# Development Summary

**Start Time:** 31 July 2026 – 10:00 PM IST

**End Time:** 1 August 2026 – 12:30 AM IST

**Total Development Time:** ~2 Hours 30 Minutes

---

# Objective

Build a working AI-powered relocation operations tracker capable of replacing WhatsApp-based relocation management with a centralized dashboard.

Features targeted:

- AI-generated relocation checklist
- AI-generated WhatsApp customer updates
- Relocation tracking dashboard
- Internal notes
- Risk identification
- Production deployment

---

# Phase 1 – Planning

- Read assignment requirements.
- Selected relocation operations as the workflow.
- Planned application structure and UI.
- Designed dashboard and relocation workflow.

Status:

✅ Completed

---

# Phase 2 – Dashboard Development

Implemented:

- Dashboard
- KPI cards
- Search
- Filters
- Relocation cards
- Timeline
- New Relocation modal

Status:

✅ Working

---

# Phase 3 – AI Checklist Integration

Initially integrated Google Gemini.

### Issue Encountered

The application failed with:

> 404 Model Not Found

The configured Gemini model had been deprecated.

### Screenshot

📷 Screenshot 2026-08-01 122215(3).png

---

### Fix

- Updated the Gemini model.
- Updated API request.
- Retested.

Checklist generation started working correctly.

### Screenshot

📷 Screenshot 2026-08-01 122719(3).png

Status:

✅ Fixed

---

# Phase 4 – WhatsApp Update Generator

Initially clicking

**Draft Customer WhatsApp Update**

returned

```
callClaude is not defined
```

### Screenshot

📷 Screenshot 2026-08-01 123753(3).png

---

### Fix

Removed the remaining Claude function.

Migrated the feature completely to Google Gemini.

Retested.

### Screenshot

📷 Screenshot 2026-08-01 124104(2).png

Status:

✅ Working

---

# Phase 5 – Dashboard Validation

Created multiple relocation records.

Verified:

- Dashboard statistics
- Risk status
- Timeline
- Owner assignment
- Search

### Screenshot

📷 Screenshot 2026-08-01 124243(2).png

Status:

✅ Working

---

# Phase 6 – Netlify Deployment

Created GitHub repository.

Connected repository with Netlify.

### Screenshot

📷 Screenshot 2026-08-01 125725(2).png

---

# Phase 7 – Deployment Visibility Issue

Initial deployment was private.

Reviewer would not be able to access the application.

### Screenshot

📷 Screenshot 2026-08-01 125837(2).png

---

### Fix

Changed project visibility.

Configured public production deployment.

### Screenshot

📷 Screenshot 2026-08-01 130312.png

Status:

✅ Fixed

---

# Phase 8 – Production Deployment

Successfully deployed the project.

Production URL:

https://quickmove-ops-tracker.netlify.app/

Verified:

- Dashboard
- AI Checklist
- WhatsApp Generator
- Notes
- Search
- Local Storage

### Screenshot

📷 Screenshot 2026-08-01 130503.png

Status:

✅ Live

---

# Phase 9 – Internal Notes

Verified notes functionality.

Operations team can maintain internal relocation history.

### Screenshot

📷 Screenshot 2026-08-01 131003.png

Status:

✅ Working

---

# Issues Resolved

### Issue 1

Deprecated Gemini model

Resolution:

Updated to the latest supported Gemini model.

---

### Issue 2

Claude function still referenced

Error:

```
callClaude is not defined
```

Resolution:

Removed Claude dependency.

Migrated entirely to Gemini.

---

### Issue 3

Deployment Visibility

Netlify deployment was private.

Resolution:

Changed project visibility and verified public deployment.

---

# AI Assistance Used

During development, AI tools were used for:

- Architecture planning
- Prompt engineering
- JavaScript debugging
- Gemini API integration
- Error diagnosis
- Deployment troubleshooting
- Documentation

Tools used:

- ChatGPT
- Google Gemini

---

# Final Deliverables

✅ Workflow Mapping (Submission 1)

✅ Working Application (Submission 2)

✅ GitHub Repository

✅ Netlify Deployment

✅ README.md

✅ the_map.md

✅ build-log.md

✅ Prompt History

✅ Demo Video

---

# Reflection

The project was developed iteratively by identifying issues, debugging them, and validating each feature before moving to the next stage.

Key improvements included:

- Replacing deprecated AI model configurations.
- Migrating remaining Claude-specific code to Google Gemini.
- Resolving deployment visibility issues.
- Deploying a working production application.
- Validating all required assignment features.

The final result is a fully functional AI-powered relocation operations tracker that enables centralized relocation management with AI-assisted checklist generation, customer communication, progress tracking, and operational logging.