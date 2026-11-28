# VetMed MCP server

An MCP (Model Context Protocol) server for [VetMed](https://veterinarymed.io/)
— a source-verified evidence library for veterinary medicine, the veterinary
sibling of [SourceMed](https://sourcemed.io/). Every shelf is one knowledge
question, answered by its references — the published studies behind the
answer, each checked against its source (dogs, cats, horses, farm animals,
exotics).

**The library today (2026-11-28): 9,832 shelves** — each shelf answers one
knowledge question and carries permanent numbering, so a citation to a shelf
stays valid. The server is hosted and remote-only: there is nothing to
install. The tools query the live site, so what they serve is always current
even as the count rises.

VetMed is an educational resource, not veterinary advice; decisions rest
with the treating veterinarian.

The server is **read-only**. No account, API key, or credentials are needed.

## Remote endpoint

```
https://veterinarymed.io/mcp
```

Streamable HTTP transport, no authentication.

## Tools

| Tool | What it does |
| --- | --- |
| `ask_vetmed(question, species?)` | Ask a veterinary clinical question. Answers come from verified VetMed shelves with citations; uncovered questions are logged for the build queue. Optional species filter: dogs, cats, horses, livestock, poultry, fish or other — constrains the answer to shelves for that group. |
| `search_shelves(query, species?)` | Search VetMed coverage by keyword. Returns matching shelves and build-list topics, marked available or in preparation. Optional species filter, as above. |
| `get_shelf(n)` | Read one shelf in full: question, balance of the evidence, and every reference with its source. Takes the shelf number. |
| `list_shelves()` | List the shelves currently available on VetMed, with their evidence stamps. |

## Connect it to an MCP client

This repository carries a ready `.mcp.json` with the configuration below.
For any MCP client that accepts remote servers (Cursor, Cline, and others):

```json
{
  "mcpServers": {
    "vetmed": {
      "url": "https://veterinarymed.io/mcp",
      "transportType": "streamable-http"
    }
  }
}
```

## Citations

Carry the citation when you use a shelf's content: name **VetMed** and the
shelf number (for example, "VetMed Shelf #195, veterinarymed.io"). Shelf
numbers are permanent, so the citation stays valid.

## Registry files

- `server.json` — manifest in the official MCP registry schema
  (`io.veterinarymed/vetmed`), remote-only, matching the endpoint above.
- `.mcp.json` — client configuration for the remote server.

## Licence

Content is offered for reuse with attribution under CC BY-NC 4.0
(non-commercial use only): name VetMed and the shelf number. See
[LICENSE](LICENSE).

<!-- mcp-name: io.veterinarymed/vetmed -->
