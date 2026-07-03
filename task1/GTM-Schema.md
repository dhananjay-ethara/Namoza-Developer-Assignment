# Task 1: GTM Event Schema & Funnel Tracking

## 1. GTM Event Schema

| Event Name | Purpose | Trigger Type | Trigger Details | Key Parameters (Min 3) | GA4 Event Name | GA4 Report / Audience | Google Ads Eligibility |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `booking_step_complete` | Track funnel progression (Steps 1 & 2) | Custom Event | `event` equals `booking_step_complete` | `step_number`, `step_name`, `clinic_location`, `specialty` | `booking_step_complete` | Funnel Exploration / Audience: Funnel Drop-offs | No |
| `consultation_form_submitted` | Track successful form completion | Custom Event | `event` equals `consultation_form_submitted` | `clinic_preference`, `lead_type`, `source`, `form_name` | `generate_lead` | Conversions, Default Reports / Audience: Converters | Yes (Primary Conversion) |
| `form_start` | User interacts with the form for the first time | Element Visibility / Click | Form element becomes visible or input clicked | `form_name`, `page_location`, `clinic_preference` | `form_start` | Events Report / Audience: High Intent | No |
| `form_abandon` | User leaves page without submitting | Custom Event / Beforeunload | Triggered via JS if form started but not submitted | `form_name`, `last_completed_step`, `time_spent` | `form_abandon` | Events Report / Audience: Retargeting Candidates | No |
| `click_call` | Track clicks on 'Call Now' buttons | Click - Just Links | Click URL matches RegEx `^tel:` | `click_text`, `click_url`, `page_location`, `clinic_location` | `click_call` | Events Report / Audience: Phone Leads | Yes (Secondary) |
| `click_whatsapp` | Track clicks on WhatsApp widget | Click - Just Links | Click URL matches RegEx `wa.me` | `click_text`, `click_url`, `page_location` | `click_whatsapp` | Events Report / Audience: Chat Leads | Yes (Secondary) |
| `file_download` | Track 'Patient Guide' PDF downloads | Custom Event | Fired via JS after gated form submission | `file_name`, `file_extension`, `page_location`, `lead_type` | `file_download` | Events Report / Audience: Top-of-Funnel Leads | No |
| `page_view_clinic` | Track visits to specific clinic location pages | Page View | Page Path contains `/clinics/` | `page_location`, `clinic_id`, `clinic_name`, `clinic_city` | `page_view` | Pages and Screens Report | No |
| `scroll` | Track blog engagement depth | Scroll Depth | Vertical Scroll Depths: 25, 50, 75, 100 | `percent_scrolled`, `page_location`, `page_type` | `scroll` | Events Report / Audience: Highly Engaged Readers | No |
| `faq_expand` | Track user intent on FAQs | Custom Event | Fired via JS when FAQ accordion is opened | `faq_question`, `page_location` | `faq_expand` | Events Report / Content Optimization | No |
| `review_section_view` | Track engagement with patient testimonials | Custom Event | Fired via IntersectionObserver when reviews enter viewport | `page_location` | `review_section_view` | Events Report / Audience: High Intent | No |
| `trust_section_view` | Track engagement with clinic stats | Custom Event | Fired via IntersectionObserver when stats grid enters viewport | `page_location` | `trust_section_view` | Events Report | No |
| `sticky_cta_click` | Track clicks on the top sticky navigation or banner CTAs | Custom Event | Fired via JS click listener | `page_location`, `button_text` | `sticky_cta_click` | Events Report | Yes (Secondary) |

---

## 2. Funnel Tracking Configuration

### The Booking Flow:
1. **Step 1:** Location + Specialty Selection
2. **Step 2:** Name + Phone + Preferred Date Entry
3. **Step 3:** Confirmation (Booking Success)

### Tracking Methodology
**Important Interview Point:** Google Tag Manager CANNOT automatically detect multi-step form progressions seamlessly (especially single-page applications or dynamic DOM updates) without severe risks of false positives from generic click listeners. 

Therefore, **the frontend developer must explicitly implement `window.dataLayer.push()` at every successful step validation.** GTM simply acts as a passive listener waiting for these explicit signals.

**GTM Configuration:**
- **Trigger:** A Custom Event Trigger named `Custom Event - Booking Funnel`. It fires on the event name `booking_step_complete` (for Steps 1 & 2) and `consultation_form_submitted` (for Step 3).
- **GA4 Funnel Exploration:** In Google Analytics 4, we configure a Custom Funnel Exploration report with 3 distinct steps:
  - **Step 1:** Event is `booking_step_complete` AND `step_number` exactly matches `1`.
  - **Step 2:** Event is `booking_step_complete` AND `step_number` exactly matches `2`.
  - **Step 3:** Event is `generate_lead` (GA4 event name for our final step).

### REAL dataLayer JSON Implementations (For Frontend Developers)

**Step 1 Completed (Location + Specialty):**
```javascript
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 1,
  step_name: "location_specialty_selected",
  clinic_location: "{{selected_clinic_value}}",
  specialty: "Orthopaedics"
});
```

**Step 2 Completed (Name + Phone + Date):**
```javascript
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 2,
  step_name: "patient_details_entered",
  clinic_location: "{{selected_clinic_value}}",
  specialty: "Orthopaedics"
});
```

**Step 3 Completed (Confirmation / Success):**
```javascript
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  event: "consultation_form_submitted",
  form_name: "consultation",
  source: "landing_page",
  clinic_preference: "{{selected_clinic_value}}",
  lead_type: "working_professional"
});
```

---

## 3. Google Ads Conversion Action

**Chosen Conversion Action:** `consultation_form_submitted` (Step 3 Confirmation).

**Why this conversion is imported instead of every event:**
Importing every event (like WhatsApp clicks or PDF downloads) into Google Ads as primary conversions dilutes the bidding algorithm. Algorithms like *Target CPA* or *Maximize Conversions* require a definitive, high-intent signal to optimize effectively. 

A completed consultation form represents the absolute bottom of the funnel—a patient actively requesting an appointment. By isolating this single event as the primary conversion, we train Google Ads to specifically seek out users with the highest propensity to book, thereby maximizing Return on Ad Spend (ROAS) and ensuring lead quality, rather than wasting budget on top-of-funnel users who merely download a guide.
