# Task 3 – Integration Design

## Integration Architecture

I would implement this integration using a custom backend API with the HubSpot CRM API and the Karix WhatsApp Business API instead of using no-code tools such as Zapier or Make. A backend-driven approach provides better security, validation, error handling, logging, and scalability.

The workflow begins when a user submits the consultation form on the landing page. The frontend sends the Name and Phone Number to a secure backend API over HTTPS. Although the assignment's landing page contains only two fields, HubSpot also requires a Clinic Preference. Therefore, the backend initially stores this value as **"Not Provided"** and it can be updated later when the clinic contacts the patient. The backend also adds the Source as **"Google Ads - Consultation Landing Page"** and the Lead Status as **"New Enquiry"**.

Before creating a contact, the backend searches HubSpot using the **Phone** property. Since HubSpot's default deduplication is based on email and this form does not collect email addresses, the backend must explicitly check whether a contact already exists with the same phone number. If a matching contact is found, the backend updates the existing record. Otherwise, it creates a new contact using the HubSpot CRM API.

After the HubSpot operation completes successfully, the backend calls the Karix WhatsApp Business API to send an automated confirmation message to the patient. Finally, the backend returns a success response to the landing page, while Google Tag Manager forwards the `consultation_form_submitted` event to GA4 and Google Ads so the campaign can optimise towards successful lead submissions.

## Biggest Failure Point and Fallback

The biggest failure point is the HubSpot API because if the lead is not successfully stored, valuable patient information may be lost. To prevent this, every submission should first be logged in the backend before calling external services. If HubSpot is temporarily unavailable, the request should be placed in a retry queue with automatic retries and proper error logging. This ensures that no lead is permanently lost.

## WhatsApp SLA Monitoring

The WhatsApp confirmation must be delivered within two minutes. Delays could occur because of Karix API outages, network issues, server failures, or queued requests during high traffic. To maintain the SLA, the backend should log timestamps for every request, monitor API response times, retry failed requests automatically with exponential backoff, and generate alerts whenever message delivery exceeds the two-minute threshold. This monitoring ensures reliable patient communication while maintaining the required service level.
