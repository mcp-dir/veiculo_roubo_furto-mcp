# Roubo e Furto de Veículo

### Roubo e Furto de Veículo for Claude, ChatGPT and AI agents

Checks whether a vehicle has an active or past theft record from the plate or chassis, with date, city, and status of the occurrence. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Versão em português](README.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `Roubo e Furto de Veículo` and **URL** `https://api.mcp.ai/p_veiculo_roubo_furto`.

### Cursor

[➕ Install Roubo e Furto de Veículo in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=veiculo_roubo_furto&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF92ZWljdWxvX3JvdWJvX2Z1cnRvIn0=)

### VS Code (Copilot Chat)

[➕ Install Roubo e Furto de Veículo in VS Code](vscode:mcp/install?name=veiculo_roubo_furto&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_veiculo_roubo_furto%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_veiculo_roubo_furto
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
Does the vehicle with plate ABC1D23 have a theft record?
Is plate ABC1D23 a stolen car?
```

---

## 1 tool available

| Tool | Description |
|---|---|
| `veiculo_roubo_furto_consultar` | Verifica se há registro ativo ou histórico de roubo ou furto para um veículo a partir da placa ou do chassi, com data, município e situação da ocorrência. |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Prepaid credit wallet, pay per use. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Read-only**, no tool changes data at the source.
- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.

**Can I use it with my own agent (not Claude/Cursor)?**
Yes, any client that speaks MCP over HTTP. URL: `https://api.mcp.ai/p_veiculo_roubo_furto`.


---

## Support

- 📧 [veiculo_roubo_furto@mcp.ai](mailto:veiculo_roubo_furto@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/veiculo_roubo_furto-mcp/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_veiculo_roubo_furto` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
