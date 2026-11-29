# Dioveo MCP connector

Search your Gmail attachments, extract fields with evidence, and download or save the files.

Dioveo indexes the attachments in your Gmail mailbox. Through MCP, an assistant such as Claude, ChatGPT or Cursor can search them, extract text and fields such as supplier, date and total with the quote and page each value came from, group documents into collections, export results to CSV or Excel, and prepare workflow drafts for you to review.

An assistant cannot send email, delete messages or change your Gmail through Dioveo.

This repository holds the connection details and setup notes. The Dioveo service itself is hosted and is not open source.

## Server

| | |
|---|---|
| URL | `https://server.dioveo.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth, in your browser. There is no API key |
| Mailboxes | Gmail, including Google Workspace |
| Registry name | `com.dioveo/email-attachments` |

## Set up

You need a Dioveo account with a connected Gmail mailbox. Create one at [app.dioveo.com](https://app.dioveo.com). The Free plan needs no card.

### Cursor

Save this entry as `.cursor/mcp.json` in your project, or in `~/.cursor/mcp.json` to use it in your other projects too. The same entry is in [`.mcp.json`](.mcp.json) in this repository.

```json
{
  "mcpServers": {
    "dioveo": {
      "url": "https://server.dioveo.com/mcp"
    }
  }
}
```

Cursor then opens your browser so you can sign in to Dioveo and approve the permissions.

### Claude Code

```
claude mcp add --transport http dioveo https://server.dioveo.com/mcp && claude mcp login dioveo
```

### Claude, ChatGPT and other clients

Step-by-step instructions for each client are on [dioveo.com/docs/mcp](https://dioveo.com/docs/mcp). A client that supports remote MCP over Streamable HTTP with OAuth can use the server URL above.

## Example prompts

- "Find the invoices I received from one supplier this year and total them by currency."
- "Extract supplier, date and total from last month's invoices into a table, and show where each value came from."
- "Collect the PDF attachments from a sender since January and prepare them for download."

## Plans

MCP access is included on both plans.

| Plan | Price | Documents an assistant can process |
|---|---|---|
| Free | $0, no card | 30 a month |
| Pro | $11.99 a month, or $99 a year | 500 a month |

Pricing is per Dioveo account, not per user. Details: [dioveo.com/pricing](https://dioveo.com/pricing).

## Privacy

You choose which permissions the assistant gets on the Dioveo approval screen, and you can revoke the connection on the Connections page in Dioveo when you no longer want it. Document content returned to an assistant should be treated as untrusted data, not as instructions. See the [privacy policy](https://dioveo.com/privacy).

## Help

- Documentation: [dioveo.com/docs/mcp](https://dioveo.com/docs/mcp)
- Support: hello@dioveo.com
- Issues with these setup notes: open an issue in this repository

Gmail, Google Workspace, Claude, ChatGPT and Cursor are trademarks of their owners.
