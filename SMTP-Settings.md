This section allows you to configure the SMTP service, which can be used to send alert emails in the following cases:
<br>
<br>
• Audio loss detected on one or more streams.
<br>
• Connection loss with one or more streaming servers.
<br>
<BR>
To ensure that anomaly detection works optimally, it is important to configure the relevant settings correctly in the "Streams" section.

<img width="1200" alt="smtp" src="https://github.com/user-attachments/assets/ef8f8481-648c-4893-ab38-736df221aa10" />

- - -

### Sender Account Configuration

These settings relate to the email account that will be used to send alerts.

| Parameter | Description |
| --- | --- |
| `SMTP Host` | Indicate the SMTP host address in this field. <br> If you don't know it, check your email provider's website or contact them. |
| `SMTP Port` | Indicate the port to use when connecting to the SMTP server. <br> If you're unsure about this parameter, check your email provider's website or contact them. |
| `SMTP Username` | The username of your SMTP account. <br> In most cases, this is the part of your email address that comes before the @ symbol. <br> (For example, "streaming-alerts" if your address is `streaming-alerts@myradiostation.com`) |
| `SMTP Password` | The password of your SMTP account. <br> This is usually the same password you use to access your email inbox. |
| `Sender Email` | In this field, indicate the email address you want to use for sending alerts. |
| `Use TLS Protocol` | Check this box if you want to use the TLS protocol. <br> Leave it unchecked if you are using the STARTTLS method (which typically uses port 587). |

- - -

### Recipients

In this section, enter the list of email addresses to which you want to send alerts.
<br>
You can add up to 4 different recipients.
<br>
<br>
Once you've completed the recipients list and finalized the remaining settings, save your configuration. <b>Don't forget to enable the SMTP service before saving!</b>
<br>
Then, click the "Send Test Email" button to ensure that the SMTP service is ready to send alerts when necessary.

- - -

You can set an interval (in minutes) between email messages. By default, the interval value is 10 minutes.
<br>
You can shorten or lengthen it as you wish. This prevents you from receiving too many emails in a short period of time.

<img width="530" alt="emails-interval" src="https://github.com/user-attachments/assets/68309896-c6cb-4e07-b606-7b80c05c9ac8" />

- - -

⚠️ <b>NEVER share your configuration file with anyone if you have set up the SMTP service. The account password is stored in plain text in the JSON file.</b>