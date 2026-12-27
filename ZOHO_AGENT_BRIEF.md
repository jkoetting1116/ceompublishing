# Zoho CRM Integration Brief — `ceompublishing.com` Bulk Order Leads

See full specification in the workspace or hand this file directly to your Zoho CRM agent.

## Exact JSON Payload Sent by `ceompublishing.com` (`POST application/json`)
```json
{
  "First_Name": "Jane",
  "Last_Name": "Smith",
  "Company": "Acme Leadership Summit",
  "Email": "jane.smith@acme.com",
  "Phone": "816-555-0199",
  "Lead_Source": "LinkedIn Ads",
  "Lead_Status": "New Inquiry",
  "Books_Requested": "Hijacked, Influence Is Chemical (Advance Copies)",
  "Books_Array": ["Hijacked", "Influence Is Chemical (Advance Copies)"],
  "Estimated_Quantity": 250,
  "Hardcopy_Options": "Branded covers (4-week lead time), Signed copies (4-week lead time)",
  "Keynote_Speaker": "Considering it",
  "Event_Date": "2027-04-15",
  "Venue": "Kansas City, MO — Loews Hotel",
  "Shipping_Destination": "United States",
  "Notes": "Need PO/invoice option for corporate procurement.",
  "UTM_Source": "linkedin",
  "UTM_Medium": "paid_social",
  "UTM_Campaign": "q1_2027_event_planners",
  "UTM_Term": "conference_planners",
  "UTM_Content": "video_ad_a",
  "GCLID": "",
  "FBCLID": "",
  "LI_Fat_ID": "abc123xyz",
  "MSCLKID": "",
  "Landing_Page": "https://ceompublishing.com/",
  "Referrer": "https://www.linkedin.com/",
  "First_Touch_Source": "linkedin",
  "First_Touch_Campaign": "q1_2027_event_planners",
  "Submitted_At": "2026-12-27T22:30:00.000Z",
  "Description": "Full formatted order + attribution summary"
}
```

## Required Zoho Side Steps
1. Add custom attribution fields on **Zoho CRM → Leads**: `UTM_Source`, `UTM_Medium`, `UTM_Campaign`, `UTM_Term`, `UTM_Content`, `GCLID`, `FBCLID`, `LI_Fat_ID`, `Landing_Page`, `Referrer`, `First_Touch_Source`, `First_Touch_Campaign`.
2. Optional bulk-order custom fields on **Leads**: `Books_Requested`, `Estimated_Quantity`, `Hardcopy_Options`, `Keynote_Speaker`, `Event_Date`, `Venue`, `Shipping_Destination`.
3. Create a **Zoho Flow Webhook → Zoho CRM Create/Update Lead** (match on `Email`) OR an **AWS Lambda + API Gateway → Zoho CRM v6 Leads Upsert** endpoint allowing CORS from `https://ceompublishing.com`.
4. Return the single `POST` endpoint URL so we can paste it into `ZOHO_LEAD_ENDPOINT` in `index.html`.
