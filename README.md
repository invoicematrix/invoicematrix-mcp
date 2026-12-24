# InvoiceMatrix MCP server

Issue and manage invoices from Claude, ChatGPT, Gemini, Cursor and other AI assistants.

[InvoiceMatrix](https://invoicematrix.com) is online invoicing software, ready for the AI era. This is the documentation of its hosted MCP server. There is nothing to install and no key to copy.

| | |
|---|---|
| **Server URL** | `https://invoicematrix.com/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth: sign in and click "Allow" |
| **Price** | Included in every plan, also in the free one |

## Connect

You need an InvoiceMatrix account. You can [create one for free](https://invoicematrix.com/register).

### Claude

1. Open **Settings → Connectors**.
2. Click **Add custom connector**, name it InvoiceMatrix and paste `https://invoicematrix.com/mcp`.
3. Click **Connect**, then **Allow** on the InvoiceMatrix page.

### ChatGPT

1. Open **Settings → Apps**.
2. Click **Create**, name it InvoiceMatrix, paste `https://invoicematrix.com/mcp` and choose OAuth. If the button is missing, turn on Developer mode in Advanced settings.
3. Click **Create**, then **Allow** on the InvoiceMatrix page.

On some ChatGPT plans the connection can only read data.

### Gemini

1. Open **Settings → Connected Apps**.
2. Paste `https://invoicematrix.com/mcp` under **Custom apps**.
3. Click **Allow** on the InvoiceMatrix page.

### Claude Code

```bash
claude mcp add --transport http invoicematrix https://invoicematrix.com/mcp
```

Then run `/mcp` in Claude Code and sign in.

### Codex CLI

```bash
codex mcp add invoicematrix --url https://invoicematrix.com/mcp && codex mcp login invoicematrix
```

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "invoicematrix": {
      "url": "https://invoicematrix.com/mcp"
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "invoicematrix": {
      "type": "http",
      "url": "https://invoicematrix.com/mcp"
    }
  }
}
```

Perplexity, Le Chat, Grok, Kimi Code and OpenCode connect with the same address.

## Example prompts

- Which issued invoices are still unpaid, and what do they add up to?
- Who are my five biggest clients by the total of issued invoices?
- Copy my last invoice as a new draft dated today.
- Mark this invoice as paid today and give me the PDF.

## Tools

The server has 37 tools.

| Area | What the assistant can do |
|---|---|
| **Documents** | List, view, draft, change, copy, issue, e-mail, mark as paid or unpaid and cancel invoices, proforma invoices, credit notes and debit notes. Get a PDF link. Delete drafts. |
| **Companies** | Manage your own companies, clients and suppliers, with their bank accounts and VAT numbers. Set the numbering series and the look of the PDF. |
| **Catalog** | Manage products, services and units of measure. List payment methods and the legal grounds for not charging VAT. |
| **Teams** | List the teams you belong to. |

## Safety

- **Confirmation first.** Every tool that creates, changes, issues, sends or deletes data first only checks the request. The server instructs the assistant to show you what will change and to go on only after your yes.
- **Read-only access.** You can allow a connection to read only. It then gets no tools that change data.
- **Your rights only.** The assistant can do what your user can do, in the teams you belong to.
- **No made-up data.** The server instructs the assistant to ask you for missing names, prices, quantities and VAT rates instead of guessing them.
- **Disconnect at any time** from **Connect AI** in InvoiceMatrix.

AI assistants can make mistakes, so check a document before you issue it. An issued document can no longer be changed, only cancelled.

## Limits

- 120 requests per minute per user.
- Issued documents count towards the monthly limit of your plan. Drafts do not.

## Links

- [AI invoicing: how it works](https://invoicematrix.com/en/blog/invoicing-with-ai)
- [REST API documentation](https://invoicematrix.com/docs/api)
- [Documentation for AI agents](https://invoicematrix.com/llms-full.txt)
