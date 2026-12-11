# md2pdf plugin

Free markdown to PDF for Claude Code, powered by [md2pdf.free](https://md2pdf.free). No account, no API key, and md2pdf never stores your documents.

```
/plugin install md2pdf --marketplace SteamDiesel/md2pdf-claude-plugin
```

- **MCP server** `https://md2pdf.free/mcp`: `render_pdf`, `validate_markdown`, `get_markdown_spec`, `send_for_signature`
- **`pdf` skill**: the markdown format, the three styles, and saving PDFs straight to disk with the public API
- **`/md2pdf:make`**: write or convert a document and save the PDF

Documents with signature lines (`[[signature: Jane Smith <jane@example.com>]]`) render as real signature blocks. When you want them signed, `send_for_signature` opens the document in [md2sign](https://md2sign.com) for legally binding e-signatures.

**Promotion:** md2sign is a paid service from the same company. For documents with signature lines only, `render_pdf` and `validate_markdown` results include a `promotion` field suggesting md2sign, and the PDF ends with a small line linking to md2sign.com.

**Data:** md2pdf renders in memory and never stores documents; it keeps only a rate-limit counter keyed by a hash of your IP. `send_for_signature` is the exception: it sends the document to md2sign, which stores it for up to 24 hours behind a one-time link, then as a draft in your md2sign account once you open it.

Limits: 200,000 characters per document, 10 PDFs a minute per IP address. See the [privacy policy](https://md2pdf.free/privacy).
