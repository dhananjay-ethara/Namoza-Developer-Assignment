# CRM Integration Architecture: Landing Page to HubSpot & WhatsApp

### End-to-End Architecture
Our architecture relies on an event-driven Webhook approach using Make.com (formerly Integromat) as the central orchestration layer. 

**The Data Flow:**
1. **Landing Page:** User submits the form. JavaScript serializes the payload.
2. **Backend/API (Make.com Webhook):** The frontend fires a POST request to a Make.com Webhook URL.
3. **HubSpot CRM:** Make.com processes the payload and interacts with the HubSpot REST API.
4. **Karix WhatsApp API:** Upon HubSpot success, Make.com triggers the Karix API to dispatch the WhatsApp message.
5. **Google Ads Conversion Tracking:** Fired entirely client-side via Google Tag Manager immediately upon form submission, decoupling ad optimization from backend sync latency.

### Why Webhooks & Make.com? (Duplicate Prevention)
I chose Make.com over the native HubSpot Forms API primarily due to **Duplicate Prevention**. 
*Very Important:* HubSpot does **NOT** deduplicate contacts by phone number by default; its native deduplication relies strictly on email addresses. Because our form intentionally omits the email field to maximize conversion rates, sending data directly to HubSpot would create duplicate records for returning users or throw validation errors.

By routing the payload to Make.com, we can enforce custom deduplication logic:
1. Make.com executes a 'Search CRM Objects' query in HubSpot targeting the exact phone number.
2. **Contact Update:** If a match is found, we update the existing contact, appending the new `Clinic Preference`, setting `Lead Status` to "New Enquiry", and updating the `Source` to "Google Ads - Landing Page".
3. **Contact Create:** If no match exists, we create a pristine new contact record with these properties.

### Failure Points, Fallbacks, and Retries
The **single biggest failure point** in this architecture is the Make.com webhook endpoint experiencing downtime or severe queue bottlenecks during traffic spikes.

**Fallback Logic & Retry Mechanism:**
To guarantee data integrity without relying on fragile frontend caching, we utilize a robust backend webhook architecture:
1. **Webhook Retry Queue:** If the Make.com endpoint returns a 500 error or times out, the API Gateway immediately places the payload into a Retry Queue with exponential backoff (e.g., retrying at 1, 5, 15, and 30 minutes).
2. **Dead Letter Queue (DLQ):** If the payload fails all retry attempts, it is routed to a Dead Letter Queue (DLQ) in AWS SQS or GCP Pub/Sub for manual developer intervention, ensuring zero data loss.
3. **Logging & Alerting:** Every DLQ entry triggers an automatic high-priority alert via PagerDuty/Slack, providing the engineering team with the exact JSON payload and HTTP error code for immediate debugging.

### WhatsApp SLA & Webhook Monitoring
The business requirement demands the Karix WhatsApp message fires within a 2-minute SLA. A backed-up queue in Make.com or Karix API throttling could break this SLA.

**Monitoring, Logging, and Alerts:**
We cannot assume an API trigger equals delivery. To strictly monitor this SLA, we must configure a secondary webhook in Make.com dedicated to listening for Karix **Delivery Receipts (DLRs)**. 
Make.com logs both the original `form_submit_time` and the `whatsapp_delivered_time` into a lightweight logging database (e.g., Supabase). We connect this to a Looker Studio dashboard. If webhook monitoring detects that the P90 delivery time creeps past 90 seconds, it triggers an automated PagerDuty/Slack **alert** to the engineering team to investigate queue health and API throttling.
