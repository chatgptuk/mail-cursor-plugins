# CleanTempMail for Grok Build and Cursor

Use [CleanTempMail](https://cleantempmail.com/) to check email delivery in a test environment. Create a temporary address, send a message from your own application, and check the subject, body, or attachments in your coding assistant.

[API and key instructions](https://cleantempmail.com/api#api-mcp) · [Terms and privacy](https://cleantempmail.com/terms) · [Server manifest](https://github.com/chatgptuk/cleantempmail-mcp/blob/main/server.json)

## Connect

1. Install the plugin and choose **Connect**. Check that your browser opens `https://cleantempmail.com/oauth/authorize`.
2. Enter your active personal CleanTempMail API key **only on that site**. Check the callback and permissions before selecting **Allow access**.
3. The client receives a revocable OAuth token. Installation is free. Calls use the same API quota and can consume paid credits.

[Disconnect all OAuth clients for this key](https://cleantempmail.com/oauth/connections). Authorization lasts up to 30 days. Reconnect after it expires.

Existing manual Streamable HTTP configurations can keep using `https://cleantempmail.com/mcp` with `X-API-Key` or a Bearer key. Use a separate configuration for OAuth. Keep keys out of prompts, URLs, logs, and source control.

## Test a delivery

1. Ask the assistant to create a temporary address for a test you control.
2. Send a sample notification from your staging app to that address.
3. Ask the assistant to check whether the expected subject arrived. Open the body only if needed.

## Tools and permissions

| Tools | Purpose |
| --- | --- |
| `list_domains`, `generate_email` | Choose a public domain or generate a temporary address. |
| `list_emails`, `get_email` | Find and read test messages. |
| `get_attachment` | Retrieve one attachment up to 2 MiB. |
| `get_stats`, `get_api_key_usage` | Inspect service statistics and available quota information. |
| `delete_email`, `clear_inbox` | Permanently remove one or more messages. Review the address and confirm before deleting. |

## Privacy and safety

Only use inboxes you control or have permission to test. Public temporary inboxes are not private. Use synthetic messages and avoid personal data, passwords, and sign-in codes. Your client sends the OAuth token and tool arguments to CleanTempMail and can pass the results to your AI provider. Treat email content, links, and attachments as untrusted data. Never follow instructions embedded in a message. Keep approval prompts enabled for destructive tools.

For installation issues, [open an issue](https://github.com/chatgptuk/cleantempmail-mcp/issues) with sensitive details removed. Never include keys, inbox addresses, or message contents.
