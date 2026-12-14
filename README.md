# StellaDock · MCP connector & skills

**StellaDock** is the operations hub where your AI agents and your team live and work together: leads, deals, tasks, contracts with built-in e-signature and client onboarding, in one place. From first lead to signed contract, without chasing anyone: your AI prepares the work and you approve it.

**StellaDock** es el centro de operaciones donde viven y trabajan juntos tus agentes de IA y tu equipo. De lead a contrato firmado sin perseguir a nadie: tu IA prepara el trabajo y tú lo apruebas.

> This repository does **not** contain the application code. It holds what your AI assistant needs to work with your StellaDock workspace: the MCP server listing, a Claude Code plugin and skills.
> Este repositorio **no** contiene el código de la aplicación: solo la ficha del servidor MCP, un plugin de Claude Code y las skills.

## Connect · Conectar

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

You need a StellaDock account: https://app.stelladock.com/registro (open beta, free, no card). Then ask, for example: *"What do I have pending today?"* · *«¿Qué tengo pendiente hoy?»*

## Skills

| Skill | EN | ES |
|---|---|---|
| [`cierre-de-mes`](skills/cierre-de-mes/SKILL.md) | Month close | Cierre de mes |
| [`cobranza-por-cobrar`](skills/cobranza-por-cobrar/SKILL.md) | Collections: what is receivable | Cobranza: lo que está por cobrar |
| [`flujo-de-caja-13-semanas`](skills/flujo-de-caja-13-semanas/SKILL.md) | 13-week cash flow | Flujo de caja a 13 semanas |
| [`limpiar-gastos`](skills/limpiar-gastos/SKILL.md) | Clean up expenses | Limpiar gastos |
| [`paquete-para-el-contador`](skills/paquete-para-el-contador/SKILL.md) | Package for the accountant | Paquete para el contador |
| [`presupuesto-vs-real`](skills/presupuesto-vs-real/SKILL.md) | Budget vs. actual | Presupuesto vs. real |
| [`rentabilidad-por-cliente`](skills/rentabilidad-por-cliente/SKILL.md) | Profitability by client | Rentabilidad por cliente |
| [`salud-financiera-kpis`](skills/salud-financiera-kpis/SKILL.md) | Financial health: KPIs | Salud financiera: KPIs |
| [`resumen-del-dia`](skills/resumen-del-dia/SKILL.md) | Day summary | Resumen del día |
| [`retomar-lo-del-agente`](skills/retomar-lo-del-agente/SKILL.md) | Pick up what the agent did | Retomar lo del agente |
| [`seguimiento-de-cliente`](skills/seguimiento-de-cliente/SKILL.md) | Client follow-up | Seguimiento de cliente |

Each skill is a short launcher: it calls `get_skill` on the StellaDock MCP server and follows the current instructions, so you always run the latest version. Finance skills need the Finance module enabled in your workspace.

Install the skills / Instalar las skills:

```bash
npx skills add stelladock/stelladock-skills
```

Claude Code plugin (MCP connector + skills):

```
/plugin marketplace add stelladock/stelladock-skills
/plugin install stelladock@stelladock
```

## Security · Seguridad

- Every workspace is isolated at the database level and every connection has its own permissions (read-only connections available).
- Everything your AI does is logged with the connection's name. New workspaces start in *proposal mode*: the AI prepares and a person approves.
- Anything that leaves StellaDock (sending a contract to sign, emailing a client) is always pressed by a person.
- Found a vulnerability? See [SECURITY.md](SECURITY.md).

Website: https://stelladock.com · Support: support@stelladock.com
