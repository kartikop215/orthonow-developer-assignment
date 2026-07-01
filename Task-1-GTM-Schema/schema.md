# Task 1 - GTM Event Schema

## Client
**OrthoNow**

## Prepared For
Namoza Developer Assignment

## Objective

This document defines the Google Tag Manager (GTM) event tracking strategy for the OrthoNow website.

The objective is to capture meaningful user interactions, measure user engagement, analyse the appointment booking funnel, create remarketing audiences in Google Analytics 4 (GA4), and provide accurate conversion tracking for Google Ads optimisation.

---

# GTM Event Schema

| Event Name | Trigger Type | Key Parameters | GA4 Report / Audience | Implementation Notes |
|------------|--------------|----------------|-----------------------|----------------------|
| booking_started | Custom Event | clinic_location, specialty, page_name | Funnel Exploration | Fired when the user begins the booking journey. Frontend pushes the event. |
| booking_step_complete | Custom Event | step_number, step_name, clinic_location, specialty | Funnel Exploration | Fired after each successfully completed booking step. |
| booking_completed | Custom Event | booking_id, clinic_location, specialty, appointment_date | Conversions Report, Google Ads Conversion | Primary business conversion event. |
| call_now_clicked | Click (Just Links) | page_name, clinic_location, device_type | Events Report, High Intent Audience | Fires when a user clicks any tel: link. |
| whatsapp_clicked | Click (Just Links) | page_name, clinic_location, device_type | Events Report, Engagement Audience | Fires when user opens WhatsApp chat. |
| patient_guide_downloaded | Custom Event | guide_name, page_name, lead_source | Lead Generation Report, Remarketing Audience | Fired only after successful guide download. |
| clinic_page_view | Page View | clinic_name, city, page_url | Pages & Screens Report | Tracks traffic distribution across clinic pages. |
| blog_scroll_depth | Scroll Depth (75%) | article_title, scroll_percentage, article_category | Engagement Report, Content Readers Audience | Fires when user reaches 75% scroll depth on blog pages. |

---

# Booking Funnel Tracking

The OrthoNow appointment booking form consists of three steps.

1. Select Clinic Location & Specialty
2. Enter Patient Details
3. Confirm Appointment

Google Tag Manager cannot automatically detect completion of custom multi-step forms.

The frontend application is responsible for pushing custom events into the `window.dataLayer`.

Google Tag Manager listens for these events using **Custom Event Triggers** and forwards them to Google Analytics 4.

These events are then used to build a Funnel Exploration report.

---

## Step 1 - Clinic & Specialty Selected

```javascript
window.dataLayer = window.dataLayer || [];

window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 1,
  step_name: "location_specialty_selected",
  clinic_location: "Koramangala",
  specialty: "Knee Replacement"
});
```

### GTM Trigger

Custom Event

Event Name

booking_step_complete

---

## Step 2 - Patient Details Entered

```javascript
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 2,
  step_name: "patient_details_entered",
  clinic_location: "Koramangala",
  patient_name: "Rahul Sharma",
  phone_number: "9876543210",
  preferred_date: "2026-07-10"
});
```

### GTM Trigger

Custom Event

Event Name

booking_step_complete

---

## Step 3 - Booking Confirmed

```javascript
window.dataLayer.push({
  event: "booking_completed",
  booking_id: "BK102938",
  clinic_location: "Koramangala",
  specialty: "Knee Replacement",
  appointment_date: "2026-07-10"
});
```

### GTM Trigger

Custom Event

Event Name

booking_completed

---

# GTM Trigger Configuration

| Booking Stage | Frontend Action | GTM Trigger | GA4 Event |
|---------------|-----------------|-------------|------------|
| Booking Started | Push booking_started | Custom Event | booking_started |
| Step 1 Completed | Push booking_step_complete | Custom Event | booking_step_complete |
| Step 2 Completed | Push booking_step_complete | Custom Event | booking_step_complete |
| Booking Confirmed | Push booking_completed | Custom Event | booking_completed |

---

# GA4 Funnel Exploration

The booking funnel will be configured in GA4 Funnel Exploration using the following sequence:

1. booking_started

↓

2. booking_step_complete (Step 1)

↓

3. booking_step_complete (Step 2)

↓

4. booking_completed

This Funnel Exploration allows the marketing team to measure:

- Funnel Completion Rate
- Step-to-Step Conversion Rate
- Drop-off Percentage
- Booking Conversion Rate

This helps identify the stage where users abandon the booking process so the UX can be improved.

---

# Google Ads Conversion

## Selected Conversion

**booking_completed**

### Why?

The purpose of the campaign is to generate confirmed consultation bookings.

Although events such as `call_now_clicked`, `whatsapp_clicked`, and `booking_started` indicate user interest, they do not guarantee that a patient has successfully booked an appointment.

The `booking_completed` event represents the actual business goal and therefore should be imported into Google Ads as the primary conversion action.

This enables Smart Bidding strategies such as Target CPA and Maximize Conversions to optimise campaigns for completed bookings instead of clicks or partial interactions.

---

# Overall Tracking Architecture

```text
                    User
                      │
                      ▼
             OrthoNow Website
                      │
          User Interaction
 (Booking, Call, WhatsApp, Guide Download)
                      │
                      ▼
     Frontend JavaScript detects action
                      │
                      ▼
     window.dataLayer.push({...})
                      │
                      ▼
         Google Tag Manager (GTM)
          │                     │
          ▼                     ▼
Google Analytics 4       Google Ads
     (GA4)              Conversion
          │
          ▼
 Funnel Exploration
 Events Reports
 Audiences
 Engagement Reports
```

## Architecture Flow

1. The user interacts with the website.
2. The frontend application pushes an event to the `window.dataLayer`.
3. Google Tag Manager listens for the custom event.
4. GTM fires the corresponding GA4 Event Tag.
5. GA4 stores the event for reporting, audience creation, and funnel analysis.
6. The `booking_completed` event is also sent to Google Ads to optimise paid campaigns.