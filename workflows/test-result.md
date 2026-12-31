Customer Confirmation Email – Test Results

Project

Kalpavriksha Interiors – Customer Confirmation Email Workflow

Objective

Verify that valid customer leads receive a personalized confirmation email after successful processing.

Test Cases

Test Case| Input| Expected Result| Status
TC01| Valid name and email| Confirmation email sent| Pending n8n test
TC02| Missing customer name| Email not sent; needs_review returned| Pending n8n test
TC03| Missing email| Email not sent; needs_review returned| Pending n8n test
TC04| Invalid email format| Email not sent; needs_review returned| Pending n8n test
TC05| Valid lead with project details| Email includes customer name, project type and message| Pending n8n test
TC06| Successful email delivery| Success status logged| Pending n8n test

Expected Email Content

Subject: Thank you for contacting Kalpavriksha Interiors!

Body:

Dear [Customer Name],

Thank you for your inquiry! We are happy that you are considering Kalpavriksha Interiors.

We offer interior design services for homes and offices in Chennai, including personalized design planning and space solutions.

Our team has received your request and will contact you soon.

Thank you,
Kalpavriksha Interiors Team

Workflow Steps

1. Receive customer lead through the Webhook.
2. Validate customer name and email.
3. Prepare a personalized confirmation email.
4. Send the email only when customer data is valid.
5. Log the successful email status.
6. Return a response to the webhook.

Configuration Required

- Import "customer-confirmation.json" into n8n.
- Configure valid sender email and SMTP credentials.
- Test with a valid customer email address.
- Verify email delivery and success status.

Testing Note

The workflow JSON and test cases have been prepared. Live email delivery and n8n execution must be tested after configuring SMTP credentials. No live email test is claimed as completed.
