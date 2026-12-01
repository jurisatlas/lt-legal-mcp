---
name: lt-legal-mcp-skill
description: Official Lithuania (LT) legislation, multi-tier court precedent research, and citation verification skill.
version: 2.0.1
author: JurisAtlas
license: MIT
---

# Lithuania Legal Research & Multi-Tier Case Law Skill (`lt-legal-mcp`)

Use this skill whenever the user asks a legal question, drafts a pleading or contract, or researches case law across any judicial instance in **Lithuania (LT)**.

## Verification & Research Rules

1. **Honest Citation Verification:** Never fabricate a statutory provision or case citation. Query `search_legislation`, `search_case_law`, `search_tiered_court_decisions`, or `verify_citation` before citing any authority (e.g., `ECLI:LT:LAT:2024:e3K300124 or TAR`). Clearly distinguish `VERIFIED_OFFICIAL_RECORD` (`official_registry_api`) from `UNCONFIRMED_WEB_MATCH` (`web_search_fallback`) and surface any `warnings`.
2. **Multi-Tier Judicial Coverage:**
   - **Tier 1 — First Instance:** 12 Apylinkės teismai (District Courts) & 2 Regionų administraciniai teismai
   - **Tier 2 — Regional & Appellate Courts (Apygardos teismai & Apeliacinis teismas):** 5 Apygardos teismai (Regional Courts: Vilnius, Kaunas, Klaipėda, Šiauliai, Panevėžys) & Lietuvos apeliacinis teismas (Court of Appeal of Lithuania)
   - **Tier 3 — Supreme & Constitutional:** Lietuvos Aukščiausiasis Teismas (LAT), Lietuvos vyriausiasis administracinis teismas (LVAT) & Konstitucinis Teismas
   - **Primary Tiered Database:** LITEKO Vieša teismų sprendimų paieška (liteko.teismai.lt — All District, Regional, Appellate & Supreme Courts) (`https://liteko.teismai.lt/viesasprendimupaieska/`)
3. **Built-in MCP Prompts:** Leverage `verify_citations_in_draft`, `research_statute_and_precedent`, and `map_court_hierarchy`.
