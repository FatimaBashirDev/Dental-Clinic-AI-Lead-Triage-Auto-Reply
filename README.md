# Dental Clinic AI Lead Triage & Auto-Reply Workflow

An automated lead-triage and response workflow built with **n8n** and **Groq** for dental clinics. It captures patient inquiries from a public intake form, classifies lead intent, generates context-aware replies without fabricating treatment prices, logs records to Google Sheets, schedules appointment requests in Google Calendar, sends front-desk alerts, and runs delayed follow-ups for booking and pricing inquiries.

## Overview

Dental front-desk teams often lose leads when appointment requests, pricing questions, and urgent complaints sit in an inbox without structured routing. This workflow standardizes intake and automates immediate triage while keeping pricing and clinical escalation safe:

- **Deterministic Intent Classification:** Classifies incoming messages into `Booking`, `Price`, `Complaint`, or `Other` using a Groq chat model configured with `Temperature = 0`.
- **Safe Pricing & Complaint Handling:** Responds politely to cost inquiries without inventing treatment fees, and flags complaints as `Urgent` for personal team outreach.
- **Calendar & Front-Desk Automation:** Creates calendar events for booking requests and emails structured front-desk alerts with category-specific subject prefixes.
- **Automated Follow-Up Loop:** Logs leads to Google Sheets, waits a configurable interval, and sends follow-up emails for eligible `Booking` and `Price` leads while excluding `Complaint` leads.

## Workflow Architecture

1. **Lead Form Trigger:** Collects `Name`, `Phone`, `Email`, `Message`, and optional `Preferred Time` via a custom-styled n8n form.
2. **Classify Leads (Groq, Temperature `0`):** Evaluates the patient message and outputs a single intent label (`Booking`, `Price`, `Complaint`, or `Other`).
3. **Intent Routing & Reply Generation:** Generates tailored responses per category (including Google Calendar event creation on booking inquiries) and formats lead fields for tracking.
4. **Save to Sheet:** Appends structured lead records (`Lead ID`, timestamp, patient details, message, preferred time, classification `Type`, `AI Reply`, and initial `Status`) to Google Sheets.
5. **Send Front-Desk Alert:** Sends a formatted email notification to the front desk with dynamic subject tags (`[NEW BOOKING]`, `[PRICE INQUIRY]`, or `[URGENT]`).
6. **Follow-Up Flow:** Checks eligibility (`Check Urgent or Booking` and `Follow-up Needed?`), waits a configured duration (`Wait` node), sends a follow-up email, and updates the sheet status to `Follow-up Sent`.

## Key Configuration & Testing Notes

- **Wait Node Timing:** Set to a short interval (such as `1 minute`) during end-to-end verification and demo recording; switch to a realistic clinic follow-up window (such as `24 hours`) and publish before production handoff.
- **Rate-Limit Spacing:** Space consecutive test submissions by at least `10 seconds` when testing against Groq API rate limits.
- **Demo Safeguards:** The public intake form includes a portfolio demonstration notice advising users not to submit real medical or sensitive personal data, paired with a view-only sample sheet.

## Tech Stack

- **Workflow Automation:** n8n (Form Trigger, Conditional Routing, Wait, Gmail, Google Sheets, Google Calendar integrations)
- **LLM Inference:** Groq Chat Model (`Temperature = 0`)
- **Data & Notifications:** Google Sheets, Google Calendar, Gmail
- **UI Styling:** Custom CSS on the n8n Form Trigger

## Repository Structure

```text
├── README.md                  # Project documentation
├── workflow.json              # Exported n8n workflow JSON (add your export here)
└── assets/                    # Screenshots and demo recordings (optional)
