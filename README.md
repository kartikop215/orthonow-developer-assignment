# 🏥 OrthoNow Developer Assignment

## Developer – Position 1 (Client Web + Martech)

**Candidate:** Kartik Bisht

---

# Project Overview

This repository contains my submission for the **Developer – Position 1 (Client Web + Martech)** assignment.

The assignment consists of three tasks focused on web development, marketing technology, analytics implementation, and CRM integration for **OrthoNow**, a chain of orthopaedic clinics.

The objective was to design a production-oriented solution that demonstrates frontend development skills, analytics implementation using Google Tag Manager (GTM), Google Analytics 4 (GA4), and integration planning with HubSpot CRM and the Karix WhatsApp Business API.

---

# Repository Structure

```text
orthonow-developer-assignment/
│
├── README.md
│
├── Task-1-GTM-Schema/
│   └── schema.md
│
├── Task-2-Landing-Page/
│   ├── index.html
│   └── pagespeed-mobile.png
│
├── Task-3-Integration/
│   └── integration.md
│
└── assets/
```

---

# Task 1 – GTM Event Schema

This task defines the analytics implementation strategy for the OrthoNow website.

It includes:

* Complete GTM Event Schema
* Event naming strategy
* Trigger types
* Event parameters
* Booking funnel tracking
* dataLayer implementation
* GTM Trigger configuration
* GA4 Funnel Exploration
* Google Ads conversion selection
* Overall tracking architecture

---

# Task 2 – Landing Page

A high-conversion consultation landing page built using:

* HTML5
* CSS3
* Vanilla JavaScript

### Features

* Mobile-first responsive design
* Two-field consultation form (Name & Phone)
* Trust indicators
* Client-side validation
* No page reload on submission
* Thank-you state
* Google Tag Manager `window.dataLayer.push()` implementation
* Console logging for GTM verification
* Lightweight structure optimized for strong Lighthouse/PageSpeed performance

---

# Task 3 – Integration Design

A production-oriented integration architecture describing how the landing page communicates with:

* HubSpot CRM
* Karix WhatsApp Business API
* Google Analytics 4
* Google Ads

The solution also covers:

* Contact creation and update flow
* Phone-based deduplication strategy
* Failure handling
* Retry mechanism
* SLA monitoring
* System architecture

---

# Technologies Used

* HTML5
* CSS3
* JavaScript (ES6)
* Google Tag Manager (GTM)
* Google Analytics 4 (GA4)
* Google Ads
* HubSpot CRM
* Karix WhatsApp Business API
* Git
* GitHub

---

# How to Run

1. Clone or download this repository.
2. Open the `Task-2-Landing-Page` folder.
3. Open `index.html` in any modern web browser.
4. Fill in the consultation form.
5. Open the browser Developer Tools (**F12 → Console**) to verify that the `window.dataLayer.push()` event is fired after successful submission.

---

# Assignment Highlights

* Production-style GTM Event Schema
* Multi-step booking funnel tracking
* GA4 Funnel Exploration planning
* Google Ads conversion strategy
* Lightweight landing page
* Mobile-first responsive design
* Secure CRM integration architecture
* HubSpot phone-based deduplication approach
* WhatsApp confirmation workflow
* Error handling and monitoring considerations

---

# Notes

This submission was prepared to demonstrate practical frontend development, analytics implementation, and system design skills while following the assignment requirements.

The landing page is intentionally lightweight to support strong Core Web Vitals and fast loading performance.

---

# Thank You

Thank you for reviewing my submission. I appreciate your time and look forward to discussing my implementation decisions during the presentation.
