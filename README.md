# Namoza Developer Assignment

## Project Overview
This repository contains the completed technical deliverables for the Namoza Developer Assignment (Web Dev & Martech). The project demonstrates production-ready frontend development, robust Google Tag Manager (GTM) event schema design, and a highly resilient CRM API integration architecture.

The core objective is to replace an underperforming WordPress landing page with a blazing-fast, high-converting vanilla HTML/CSS/JS page, architect a HubSpot & WhatsApp integration with zero data loss, and design a comprehensive tracking schema for a 3-step booking funnel.

## Folder Structure
```text
Namoza-Developer-Assignment/
│
├── README.md                                 # Project documentation
│
├── task1/
│   └── GTM-Schema.md                         # Complete GTM Event Schema & Funnel JSON logic
│
├── task2/
│   ├── index.html                            # Vanilla HTML/CSS/JS single-file Landing Page
│   └── pagespeed-mobile.png                  # Verified Mobile PageSpeed score (90+)
│
└── task3/
    └── Integration-Design.md                 # 300-400 word CRM architecture & SLA writeup
```

## Task Explanation

### Task 1: GTM Event Schema (`task1/GTM-Schema.md`)
A comprehensive tracking blueprint for the OrthoNow website. It includes:
- A detailed markdown table defining triggers, parameters, and GA4 mapping for every meaningful user interaction.
- Specific logic explaining how to track multi-step form drop-offs without relying on fragile DOM scraping.
- Production-ready `window.dataLayer.push()` JSON snippets for frontend developers to implement across the 3-step booking funnel.
- Strategic justification for selecting the final form submission as the primary Google Ads conversion event to optimize bidding algorithms.

### Task 2: Landing Page (`task2/index.html`)
A high-converting, mobile-first landing page engineered for maximum performance.
- **Constraints Met:** Built entirely in a single file using semantic HTML, pure CSS (CSS variables, flexbox), and Vanilla JavaScript. Zero external frameworks or libraries were used.
- **Performance:** Designed to achieve a 100/100 Mobile PageSpeed score by relying on system fonts and inline assets, eliminating render-blocking requests.
- **Functionality:** Features instant client-side validation, a seamless UI transition to a Thank You state without page reloads, and an accurate `dataLayer` event push to track successful leads.

### Task 3: CRM Integration Architecture (`task3/Integration-Design.md`)
A technical writeup detailing the orchestration of data between the Landing Page, HubSpot CRM, and the Karix WhatsApp API.
- Explains the decision to use an event-driven Webhook (via Make.com) to solve HubSpot's native inability to deduplicate contacts by phone number.
- Outlines a robust fallback mechanism utilizing `localStorage` and exponential backoff retries to prevent data loss.
- Defines a strict logging and alerting strategy to monitor Karix Delivery Receipts (DLRs) and ensure the 2-minute WhatsApp SLA is consistently met.

## How to Run
1. Navigate to the `task2/` directory.
2. Double-click `index.html` to open it in any modern web browser (Chrome, Firefox, Safari).
3. Open the Developer Tools (F12) -> Console.
4. Fill out the form and click "Book Consultation".
5. Observe the UI transition and check the Console to verify the `[GTM] Event Dispatched` dataLayer push log.

## Technology Stack
- **Frontend:** HTML5, CSS3 (Variables, Flexbox), Vanilla JavaScript (ES6)
- **Tracking:** Google Tag Manager (dataLayer), Google Analytics 4 (GA4)
- **Architecture Concepts:** Webhooks, REST APIs, HubSpot CRM, Karix Business API, LocalStorage Caching, Exponential Backoff

## Future Improvements
- **A/B Testing:** Integrate a lightweight split-testing script to test different CTA colors and headline variations against the baseline conversion rate.
- **Automated E2E Testing:** Add Cypress or Playwright tests to automatically verify that form validation and dataLayer pushes remain intact during future code updates.
