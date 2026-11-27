[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Lietuvių**

# Oficiali teisinė paieška jūsų AI asistentui — Lietuva (`lt-legal-mcp`)

Šis nemokamas tik skaitymo režimu veikiantis Model Context Protocol (MCP) serveris sujungia jūsų AI programą (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) tiesiogiai su Teisės aktų registru (`e-tar.lt`) ir LITEKO teismų sprendimų paieška (`liteko.teismai.lt`) šaliai **Lietuva**.

**Nemokama & Atvirasis kodas (MIT) · Tik skaitymas iš oficialių portalų · Be API raktų · Neliečia asmeninių failų · Pašalinimas 1 paspaudimu**

---

## Paprastas diegimas (Be programavimo, be ZIP)

> [!TIP]
> **1 failo diegimo programa (Be ZIP išskleidimo):** Atsisiųskite tik vieną failą žemiau ir dukart spustelėkite — ji fone automatiškai atsisiųs visus reikiamus failus iš GitHub ir atvers sąrankos langą. Visas ZIP (`<> Code` → `Download ZIP`) lieka pasiekiamas pasirinktinai.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/lt-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/lt-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Reikia kelių šalių? Naudokite **[Vieningą kelių šalių diegimo programą (jurisatlas/cli)](https://github.com/jurisatlas/cli)** arba **[jurisatlas-mcp](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Atsisiųsti 1 failą:** Spustelėkite Windows (`.bat`) arba macOS (`.command`) nuorodą aukščiau (arba pasirenkamą visą ZIP).
2. **Dukart spustelėkite paleidimui:** Paleidiklis fone automatiškai atsisiunčia naujausius failus iš GitHub ir atveria diegimo vedlį.
3. **Prijungti AI programas:** Peržiūrėkite automatiškai aptiktas AI programas (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), spustelėkite **Install to Selected AI Clients** ir iš naujo paleiskite AI programą.

**Pastaba dėl ChatGPT Desktop / Web ir Claude Web:** Šios programos naudoja nuotolinį HTTPS MCP URL (`--transport streamable-http`, žr. žemiau).

### Prisijungimas per MCP nuorodą arba JSON

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `lt-legal-mcp` via `https://github.com/jurisatlas/lt-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `lt-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Matote Windows SmartScreen arba macOS Gatekeeper įspėjimą? (Įprasta & Saugu)</b></summary>

- **Windows (SmartScreen):** Spustelėkite **Daugiau informacijos (More info)** → **Vykdyti bet kokiu atveju (Run anyway)**.
- **macOS (Gatekeeper / Sequoia):** Atidarykite **System Settings → Privacy & Security** ir spustelėkite **Open Anyway**.

</details>

**Saugumas & Pašalinimas 1 paspaudimu:** Veikia tik skaitymo režimu viešuose oficialiuose portaluose ir neliečia asmeninių failų. Norėdami pašalinti, dar kartą atidarykite diegimo įrankį ir spustelėkite **Uninstall / Remove**.

---

## Išbandykite iš karto: 3 pavyzdinės užklausos

1. > Patikrink nuorodą `ECLI:LT:LAT:2024:e3K300124 or TAR` oficialiuose Lietuva registruose ir apibendrink pagrindinę teisės normą.
2. > Rask galiojančius teisės aktus ir teismų praktiką šalyje Lietuva konkrečiu teisiniu klausimu su oficialiomis nuorodomis.
3. > Apibūdink trijų pakopų teismų sistemą šalyje Lietuva ir surask naujesnių apeliacinės instancijos sprendimų.

---

## Teismų pakopos ir oficialūs šaltiniai

| Teismų pakopa | Apimami teismai |
|:---|:---|
| **I pakopa (12 Apylinkės ir Regionų administraciniai teismai)** | 12 Apylinkės teismai (District Courts) & 2 Regionų administraciniai teismai |
| **II pakopa (5 Apygardos teismai ir Lietuvos apeliacinis teismas)** | 5 Apygardos teismai (Regional Courts: Vilnius, Kaunas, Klaipėda, Šiauliai, Panevėžys) & Lietuvos apeliacinis teismas (Court of Appeal of Lithuania) |
| **III pakopa (LAT, LVAT ir Konstitucinis Teismas)** | Lietuvos Aukščiausiasis Teismas (LAT), Lietuvos vyriausiasis administracinis teismas (LVAT) & Konstitucinis Teismas |

- **Teisės aktų registras (e-tar.lt Open API):** [https://www.e-tar.lt](https://www.e-tar.lt) (`e-tar.lt`, `lrs.lt`, `infolex.lt`)
- **LITEKO Vieša teismų sprendimų paieška (liteko.teismai.lt — All District, Regional, Appellate & Supreme Courts):** [https://liteko.teismai.lt/viesasprendimupaieska/](https://liteko.teismai.lt/viesasprendimupaieska/) (`teismai.lt`, `liteko.teismai.lt`, `lat.lt`, `lvat.lt`, `lrkt.lt`, `infolex.lt`)

---

<details>
<summary><b>Techninė informacija kūrėjams (6 MCP įrankiai, 3 užklausos, uvx, rankinis JSON & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Lithuania. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Lithuania, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Regional & Appellate Courts (Apygardos teismai & Apeliacinis teismas), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Lithuania. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Lithuania citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/lt-legal-mcp/archive/refs/heads/main.zip lt-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/lt-legal-mcp/archive/refs/heads/main.zip lt-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "lt-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/lt-legal-mcp/archive/refs/heads/main.zip",
        "lt-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "lt-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/lt-legal-mcp/archive/refs/heads/main.zip",
        "lt-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Ne teisinė konsultacija:** JurisAtlas yra tyrimų pagalbinė priemonė. Teisės aktus visada tikrinkite oficialiuose registruose. Tik `VERIFIED_OFFICIAL_RECORD` gaunamas iš oficialios API. ([MIT License](../LICENSE))
