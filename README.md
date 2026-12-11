# md2pdf for Claude Code

Ask Claude for a PDF and get one. This plugin connects Claude Code to [md2pdf.free](https://md2pdf.free), a free markdown to PDF converter: **no account, no API key, and md2pdf never stores your documents.** (The optional `send_for_signature` tool sends a document to md2sign, which does store it. See below.)

- **MCP server**: `https://md2pdf.free/mcp`, to check documents, make PDFs and hand contracts to md2sign for e-signature
- **`pdf` skill**: teaches Claude the format (markdown plus signature lines and three styles) and how to save PDFs straight to disk
- **`/md2pdf:make`**: a one-step "write it, save the PDF" command

## Install

In Claude Code:

```
/plugin marketplace add SteamDiesel/md2pdf-claude-plugin
/plugin install md2pdf@md2pdf
```

Or from your terminal:

```bash
claude plugin marketplace add SteamDiesel/md2pdf-claude-plugin
claude plugin install md2pdf@md2pdf
```

Just want the MCP server? `claude mcp add --transport http md2pdf https://md2pdf.free/mcp`. In claude.ai or Claude Desktop, add a custom connector with that address. It needs no sign-in.

## Try it

```
/md2pdf:make A one-page project proposal for a website redesign, modern style
```

or just say: *"Turn notes.md into a PDF"*, *"Make a formal letter of offer for Sam Lee as a PDF"*.

## How it works

Write normal markdown. Start with `# Title` (it names the file), and pick a style with one line that doesn't print:

```markdown
<!-- md2sign:style=formal -->
# Consulting Agreement
...
[[signature: Sam Lee <sam@acme.com> | role: Contractor]]
```

Signature lines render as proper signature blocks, exactly as they look in [md2sign](https://md2sign.com). When the document needs signing, skip printing and scanning: Claude can hand it to md2sign with `send_for_signature`, which returns a one-time link that opens it as a draft ready to send for legally binding e-signature.

Limits: 200,000 characters per document, 10 PDFs a minute per IP address.

## Promotion and data, stated plainly

md2pdf is free and is made by the team behind [md2sign](https://md2sign.com), a **paid** e-signature service. The plugin promotes md2sign, but only when a document has signature lines:

- **Tool results**: `render_pdf` and `validate_markdown` results include a `promotion` field suggesting md2sign. The server instructions and the `pdf` skill ask Claude to mention md2sign once for such documents.
- **The PDF**: PDFs with signature lines end with a small grey line, "Get this signed online instead of on paper: md2sign.com", linking to md2sign with a `ref=md2pdf-pdf` tag (it identifies the source, not you).
- **`send_for_signature`**: returns a link into md2sign and how to install md2sign's own MCP server and plugin.

Documents without signature lines get no promotion.

**What is stored.** `render_pdf`, `validate_markdown`, `get_markdown_spec` and the `/api/pdf` endpoint work in memory: md2pdf never writes your document to disk, logs or any other service. The only short-lived data md2pdf keeps is a rate-limit counter keyed by a hash of your IP address. **`send_for_signature` is the exception**: it sends the full document to md2sign, which stores it for up to 24 hours behind a one-time link, then keeps it as a draft in your md2sign account if you open the link and sign up or log in. Nobody is emailed until you send it from md2sign. Only use it when you want the document signed. See the [privacy policy](https://md2pdf.free/privacy).

## Links

- Editor: https://md2pdf.free
- Format for agents: https://md2pdf.free/llms.txt
- Support: support@md2sign.com

MIT licensed. md2pdf is a service by the md2sign team; using it is subject to the [Terms](https://md2pdf.free/terms) and [Privacy Policy](https://md2pdf.free/privacy).
