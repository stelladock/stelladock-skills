<h1 align="center">
  <img src=".github/readme/icon.png" width="72" height="72" alt=""><br>
  StellaDock · MCP connector &amp; skills
</h1>

<p align="center">
  <a href="LICENSE"><img alt="license: MIT" src="https://img.shields.io/badge/license-MIT-2A2A2E?style=flat-square&labelColor=0F0F10"></a>
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=com.stelladock"><img alt="MCP Registry: com.stelladock/stelladock" src="https://img.shields.io/badge/MCP_Registry-com.stelladock%2Fstelladock-2A2A2E?style=flat-square&labelColor=0F0F10"></a>
  <img alt="auth: OAuth 2.1 · no API keys" src="https://img.shields.io/badge/auth-OAuth_2.1_%C2%B7_no_API_keys-2A2A2E?style=flat-square&labelColor=0F0F10">
  <a href="#skills"><img alt="skills: 11" src="https://img.shields.io/badge/skills-11-DCF43C?style=flat-square&labelColor=0F0F10"></a>
  <a href="#skills"><img alt="Claude Code: plugin" src="https://img.shields.io/badge/Claude_Code-plugin-FF8A5B?style=flat-square&labelColor=0F0F10"></a>
</p>

<p align="center"><b>Your AI does the work. You approve it.</b></p>

<p align="center"><b>English</b> · <a href="README.es.md">Español</a></p>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/demo-oscuro.gif">
  <img src=".github/readme/demo-claro.gif" width="900" alt="Animated demo with fictitious data: the user asks their AI what is pending today, StellaDock answers with the items waiting for review, then the AI moves the Cocina Doña Lupe deal to Negotiation and the pipeline board updates">
</picture>
<br><sub>Demo with fictitious data</sub>
</p>

<p align="center">
  <a href="https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=StellaDock&connectorUrl=https%3A%2F%2Fapp.stelladock.com%2Fapi%2Fmcp%2Ffull"><img alt="Add to Claude" src="https://img.shields.io/badge/Add_to_Claude-one_click-DCF43C?style=for-the-badge&labelColor=0F0F10"></a>
  <a href="#skills"><img alt="Install the skills" src="https://img.shields.io/badge/npx_skills_add-stelladock%2Fstelladock--skills-2A2A2E?style=for-the-badge&labelColor=0F0F10"></a>
</p>


**StellaDock** is the operations hub where your AI agents and your team live and work together: leads, deals, tasks, contracts with built-in e-signature and client onboarding, in one place. From first lead to signed contract, without chasing anyone: your AI prepares the work and you approve it.

## See it

Screenshots from a demo workspace with fictitious data.

<table>
<tr>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/dashboard-oscuro.webp">
  <img src=".github/readme/dashboard-claro.webp" alt="Today screen: items prepared by Claude, ChatGPT and Gemini waiting for a person to review and sign, open pipeline and next 7 days">
</picture>

<sub><b>Today</b> · what your agents prepared, waiting for your OK</sub>

</td>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/tareas-oscuro.webp">
  <img src=".github/readme/tareas-claro.webp" alt="Task list grouped by due date, with tasks delegated to Claude and ChatGPT marked «vía Claude» / «vía ChatGPT»">
</picture>

<sub><b>Tasks</b> · people and agents on the same list</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/pipeline-oscuro.webp">
  <img src=".github/readme/pipeline-claro.webp" alt="Sales pipeline board with deals by stage, open and weighted value">
</picture>

<sub><b>Pipeline</b> · deals by stage, with value and next step</sub>

</td>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/finanzas-oscuro.webp">
  <img src=".github/readme/finanzas-claro.webp" alt="Finance summary: collected, expenses, estimated profit and margin, with a daily collected chart">
</picture>

<sub><b>Finance</b> · what came in, what went out, what is owed</sub>

</td>
</tr>
</table>

> This repository does **not** contain the application code. It holds what your AI assistant needs to work with your StellaDock workspace: the MCP server listing, a Claude Code plugin and skills.

## Connect

MCP server (remote, Streamable HTTP, OAuth 2.1 with dynamic client registration, no API keys):

```
https://app.stelladock.com/api/mcp/full
```

| Client | How |
|---|---|
| **Claude** (web, desktop) | [Add StellaDock in one click](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=StellaDock&connectorUrl=https%3A%2F%2Fapp.stelladock.com%2Fapi%2Fmcp%2Ffull) → *Add* → sign in to StellaDock and choose permissions |
| **Claude Code** | `claude mcp add --transport http stelladock https://app.stelladock.com/api/mcp/full` or install the plugin below |
| **Cursor** | [Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=stelladock&config=eyJ1cmwiOiJodHRwczovL2FwcC5zdGVsbGFkb2NrLmNvbS9hcGkvbWNwL2Z1bGwifQ==) |
| **VS Code** | Command palette → *MCP: Add Server* → HTTP → `https://app.stelladock.com/api/mcp/full` |
| **ChatGPT** (Business/Enterprise/Edu, or Pro developer mode) | Settings → Connectors → Create → paste the URL above |
| Other MCP clients | Add a remote server with the URL above |

You need a StellaDock account: https://app.stelladock.com/registro (open beta, free, no card). Then ask, for example: *"What do I have pending today?"*

## Skills

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-skills-oscuro.webp">
  <img src=".github/readme/hero-skills-claro.webp" alt="A skill run: the user asks their AI what is pending today; the AI calls list_tasks on StellaDock and answers with the items waiting for review">
</picture>

| Skill | What it does |
|---|---|
| [`cierre-de-mes`](skills/cierre-de-mes/SKILL.md) | Month close |
| [`cobranza-por-cobrar`](skills/cobranza-por-cobrar/SKILL.md) | Collections: what is receivable |
| [`flujo-de-caja-13-semanas`](skills/flujo-de-caja-13-semanas/SKILL.md) | 13-week cash flow |
| [`limpiar-gastos`](skills/limpiar-gastos/SKILL.md) | Clean up expenses |
| [`paquete-para-el-contador`](skills/paquete-para-el-contador/SKILL.md) | Package for the accountant |
| [`presupuesto-vs-real`](skills/presupuesto-vs-real/SKILL.md) | Budget vs. actual |
| [`rentabilidad-por-cliente`](skills/rentabilidad-por-cliente/SKILL.md) | Profitability by client |
| [`salud-financiera-kpis`](skills/salud-financiera-kpis/SKILL.md) | Financial health: KPIs |
| [`resumen-del-dia`](skills/resumen-del-dia/SKILL.md) | Day summary |
| [`retomar-lo-del-agente`](skills/retomar-lo-del-agente/SKILL.md) | Pick up what the agent did |
| [`seguimiento-de-cliente`](skills/seguimiento-de-cliente/SKILL.md) | Client follow-up |

Each skill is a short launcher: it calls `get_skill` on the StellaDock MCP server and follows the current instructions, so you always run the latest version. Finance skills need the Finance module enabled in your workspace.

Install the skills:

```bash
npx skills add stelladock/stelladock-skills
```

Claude Code plugin (MCP connector + skills):

```
/plugin marketplace add stelladock/stelladock-skills
/plugin install stelladock@stelladock
```

## Security

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/bandeja-oscuro.webp">
  <img src=".github/readme/bandeja-claro.webp" alt="Approvals screen: work proposed by the team and by AI agents waits for a person to approve or reject it">
</picture>

- Every workspace is isolated at the database level and every connection has its own permissions (read-only connections available).
- Everything your AI does is logged with the connection's name. New workspaces start in *proposal mode*: the AI prepares and a person approves.
- Anything that leaves StellaDock (sending a contract to sign, emailing a client) is always pressed by a person.
- Found a vulnerability? See [SECURITY.md](SECURITY.md).

Website: https://stelladock.com · Support: support@stelladock.com
