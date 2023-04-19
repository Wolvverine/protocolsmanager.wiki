## About Email sending
This is new optional feature, which provide automatic email sending with generated protocol to user or/and defined group.
So you can:
1. Generate PDF and automatically send email to user or/and defined group with protocol,
2. Send protocol manually to defined group,
3. Send protocol manually to any recipients.
## Configuring GLPI email settings
Protocols Manager use GLPI notification emails configuration to send messages. If you do not have configured email notifications yet, go to Setup -> Notifications and enable _notification followup_ and _notification followup via emai_l. Then click on _email followups configuration_.
Now you can set your email server settings. If test email works, that's it.
## Configuring Protocols Manager email templates
Go to Setup->Plugins->Protocols Manager. Then go to _Email Configuration tab_. Now you can define subject, content and recipients. Save your config.
Now you can select your email template from template settings if you want to send emails automatically.
## Sending emails manually
Go to user and protocols manager tab. Click on 'send email' button. In opened window you can send email with template settings or set the subject, content and recipients manually.