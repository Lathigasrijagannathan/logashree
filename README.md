AAE-216-W2-05 – Customer Confirmation Email in Lead Workflow

Project Overview

Kalpavriksha Interiors is an interior design studio in Chennai. This project automates customer confirmation emails after a new lead is successfully processed.

Objective

To send a personalized confirmation email to every valid customer who submits an enquiry.

Workflow

1. Receive customer lead details through an n8n Webhook.
2. Validate the customer name and email address.
3. Prepare a personalized email using customer details.
4. Send the confirmation email only for valid leads.
5. Record a success status after the email node completes.
6. Return the workflow response.

Email Template

Subject: Thank you for contacting Kalpavriksha Interiors!

Greeting: Dear [Customer Name],

The email thanks the customer for their enquiry and briefly introduces Kalpavriksha Interiors' home and office interior design services in Chennai.

Files

- "workflows/email-template.json" – Email subject and body template.
- "workflows/customer-confirmation.json" – n8n workflow JSON.
- "workflows/test-results.md" – Test cases and results.

How to Run

1. Open n8n.
2. Import "workflows/customer-confirmation.json".
3. Configure the Email Send node with a verified sender address and SMTP credentials.
4. Check the customer email mapping and email template.
5. Activate or test the workflow using the webhook URL.
6. Submit a valid test lead and verify email delivery and success logging.

Validation

- Valid customer name and email: confirmation email is sent.
- Missing or invalid customer details: email is not sent.
- Successful email execution: status is recorded.

Acceptance Criteria

- [ ] Confirmation email is sent to the customer's email address.
- [ ] Email contains a personalized greeting and thank-you message.
- [ ] Email template is configurable in n8n.
- [ ] Email is sent only for valid leads.
- [ ] Successful email sending is logged.

Testing Status

The workflow JSON and test cases have been prepared. Actual n8n execution, SMTP configuration, email delivery and success logging are pending verification.

Technologies

- n8n
- Email automation
- JSON
- Webhook
- Data validation
