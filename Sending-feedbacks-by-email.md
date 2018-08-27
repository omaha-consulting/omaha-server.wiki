To enable sending feedbacks by email follow the next steps:
1. [Configure and verify SES emails](https://docs.aws.amazon.com/ses/latest/DeveloperGuide/quick-start.html). Initially, the sandbox mode is enabled and it has some restrictions (200 messages per 24 hours, sending only to verified email addresses). So, you need to verify both emails(sender and recipient) to test this feature.
After that, you can [move out from the Sandbox](https://docs.aws.amazon.com/ses/latest/DeveloperGuide/request-production-access.html).
2. Set up the **EMAIL_SENDER** and **EMAIL_RECIPIENTS** (one email or a comma-separated list of emails) environment variables.
3. Use Omaha-server version **0.7.0 or later**.
4. Send a feedback via your application and check emails.
