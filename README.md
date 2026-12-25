# Test email delivery in Grok Build and Cursor

Choose one of the two plugins below to check mail sent from your own test application. Generate an address, send a synthetic notification from your application, and ask Cursor to check the subject and the attachment names. Each plugin connects directly to its own remote MCP endpoint over HTTPS.

| Plugin and configuration | API and quota details | Terms and privacy |
| --- | --- | --- |
| [CleanTempMail](cleantempmail/) | [CleanTempMail API](https://cleantempmail.com/api#api-mcp) | [CleanTempMail terms](https://cleantempmail.com/terms) |
| [GPTMail](gptmail/) | [GPTMail API](https://mail.chatgpt.org.uk/api/#api-mcp) | [GPTMail terms](https://mail.chatgpt.org.uk/terms/) |

The plugins are free to install. You need a key from the service you choose. API calls use the same quotas as direct access to that service and can consume paid quota. Choose **Connect** and enter your personal API key on the corresponding mail site. Review the permissions and callback, then approve OAuth access. Your client receives a revocable token. Keep credentials out of chat, source control, and logs. Existing manual API key configurations still work.

Revoke OAuth access on [CleanTempMail](https://cleantempmail.com/oauth/connections) or [GPTMail](https://mail.chatgpt.org.uk/oauth/connections). Each site maintains separate authorizations.

Public temporary inboxes are unsuitable for confidential data. Use synthetic test messages in inboxes you control. Treat messages and attachments as untrusted. Review the target and confirm before deleting a message or clearing an inbox. Neither plugin sends email.

For help, [open an issue](https://github.com/chatgptuk/mail-cursor-plugins/issues) without credentials, addresses, or message content.

## License

The plugin configurations and documentation in this repository are distributed under the [MIT License](LICENSE). The hosted services and their server software are separate. No trademark rights are granted.
