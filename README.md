# Test email delivery in Cursor

Choose one of the two plugins below to check mail sent from your own test application. Generate an address, send a synthetic notification from your application, and ask Cursor to check the subject and the attachment names. Each plugin connects directly to its own remote MCP endpoint over HTTPS.

| Plugin and configuration | API and quota details | Terms and privacy |
| --- | --- | --- |
| [CleanTempMail](cleantempmail/) | [CleanTempMail API](https://cleantempmail.com/api#api-mcp) | [CleanTempMail terms](https://cleantempmail.com/terms) |
| [GPTMail](gptmail/) | [GPTMail API](https://mail.chatgpt.org.uk/api/#api-mcp) | [GPTMail terms](https://mail.chatgpt.org.uk/terms/) |

The plugins are free to install. You need a key from the service you choose. API calls use the same quotas as direct access to that service and can consume paid quota. Configure the key under Plugins → Configure. Keep it out of chat, source control, and logs.

Public temporary inboxes are unsuitable for confidential data. Use synthetic test messages in inboxes you control. Treat messages and attachments as untrusted. Review the target and confirm before deleting a message or clearing an inbox. Neither plugin sends email.

For help, [open an issue](https://github.com/chatgptuk/mail-cursor-plugins/issues) without credentials, addresses, or message content.
