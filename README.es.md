<h1 align="center">
  <img src=".github/readme/icon.png" width="72" height="72" alt=""><br>
  StellaDock · conector MCP y skills
</h1>

<p align="center">
  <a href="LICENSE"><img alt="licencia: MIT" src="https://img.shields.io/badge/licencia-MIT-2A2A2E?style=flat-square&labelColor=0F0F10"></a>
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=com.stelladock"><img alt="MCP Registry: com.stelladock/stelladock" src="https://img.shields.io/badge/MCP_Registry-com.stelladock%2Fstelladock-2A2A2E?style=flat-square&labelColor=0F0F10"></a>
  <img alt="acceso: OAuth 2.1 · sin claves de API" src="https://img.shields.io/badge/acceso-OAuth_2.1_%C2%B7_sin_claves_de_API-2A2A2E?style=flat-square&labelColor=0F0F10">
  <a href="#skills"><img alt="skills: 11" src="https://img.shields.io/badge/skills-11-DCF43C?style=flat-square&labelColor=0F0F10"></a>
  <a href="#skills"><img alt="Claude Code: plugin" src="https://img.shields.io/badge/Claude_Code-plugin-FF8A5B?style=flat-square&labelColor=0F0F10"></a>
</p>

<p align="center"><b>Tu IA hace el trabajo. Tú lo apruebas.</b></p>

<p align="center"><a href="README.md">English</a> · <b>Español</b></p>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/demo-oscuro.gif">
  <img src=".github/readme/demo-claro.gif" width="900" alt="Demo animada con datos ficticios: el usuario le pregunta a su IA qué tiene pendiente hoy, StellaDock responde con lo que espera revisión y después la IA mueve el trato de Cocina Doña Lupe a Negociación y el tablero del pipeline se actualiza">
</picture>
<br><sub>Demo con datos ficticios</sub>
</p>

<p align="center">
  <a href="https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=StellaDock&connectorUrl=https%3A%2F%2Fapp.stelladock.com%2Fapi%2Fmcp%2Ffull"><img alt="Añadir a Claude" src="https://img.shields.io/badge/A%C3%B1adir_a_Claude-un_clic-DCF43C?style=for-the-badge&labelColor=0F0F10"></a>
  <a href="#skills"><img alt="Instalar las skills" src="https://img.shields.io/badge/npx_skills_add-stelladock%2Fstelladock--skills-2A2A2E?style=for-the-badge&labelColor=0F0F10"></a>
</p>

**StellaDock** es el centro de operaciones donde viven y trabajan juntos tus agentes de IA y tu equipo: leads, tratos, tareas, contratos con firma electrónica propia y alta de clientes, en un solo sitio. De lead a contrato firmado sin perseguir a nadie: tu IA prepara el trabajo y tú lo apruebas.

## Así se ve

Capturas de un espacio de demostración con datos ficticios.

<table>
<tr>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/dashboard-oscuro.webp">
  <img src=".github/readme/dashboard-claro.webp" alt="Pantalla Hoy: lo que prepararon Claude, ChatGPT y Gemini esperando que una persona lo revise y lo firme, pipeline abierto y próximos 7 días">
</picture>

<sub><b>Hoy</b> · lo que prepararon tus agentes, esperando tu OK</sub>

</td>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/tareas-oscuro.webp">
  <img src=".github/readme/tareas-claro.webp" alt="Lista de tareas por fecha, con tareas delegadas a Claude y ChatGPT marcadas «vía Claude» y «vía ChatGPT»">
</picture>

<sub><b>Tareas</b> · personas y agentes en la misma lista</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/pipeline-oscuro.webp">
  <img src=".github/readme/pipeline-claro.webp" alt="Tablero del pipeline de ventas con tratos por etapa, valor abierto y ponderado">
</picture>

<sub><b>Pipeline</b> · tratos por etapa, con valor y siguiente paso</sub>

</td>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/finanzas-oscuro.webp">
  <img src=".github/readme/finanzas-claro.webp" alt="Resumen de finanzas: cobrado, gastos, beneficio estimado y margen, con una gráfica de cobros por día">
</picture>

<sub><b>Finanzas</b> · lo que entró, lo que salió y lo que te deben</sub>

</td>
</tr>
</table>

> Este repositorio **no** contiene el código de la aplicación. Tiene lo que tu asistente de IA necesita para trabajar con tu espacio de StellaDock: la ficha del servidor MCP, un plugin de Claude Code y las skills.

## Conectar

Servidor MCP (remoto, Streamable HTTP, OAuth 2.1 con registro dinámico de clientes, sin claves de API):

```
https://app.stelladock.com/api/mcp/full
```

| Cliente | Cómo |
|---|---|
| **Claude** (web, escritorio) | [Añade StellaDock en un clic](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=StellaDock&connectorUrl=https%3A%2F%2Fapp.stelladock.com%2Fapi%2Fmcp%2Ffull) → *Add* → entra en StellaDock y elige los permisos |
| **Claude Code** | `claude mcp add --transport http stelladock https://app.stelladock.com/api/mcp/full` o instala el plugin de abajo |
| **Cursor** | [Instalar en Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=stelladock&config=eyJ1cmwiOiJodHRwczovL2FwcC5zdGVsbGFkb2NrLmNvbS9hcGkvbWNwL2Z1bGwifQ==) |
| **VS Code** | Paleta de comandos → *MCP: Add Server* → HTTP → `https://app.stelladock.com/api/mcp/full` |
| **ChatGPT** (Business/Enterprise/Edu, o Pro en modo desarrollador) | Settings → Connectors → Create → pega la URL de arriba |
| Otros clientes MCP | Añade un servidor remoto con la URL de arriba |

Necesitas una cuenta de StellaDock: https://app.stelladock.com/registro (beta abierta, gratis, sin tarjeta). Luego pregúntale, por ejemplo: *«¿Qué tengo pendiente hoy?»*

## Skills

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-skills-oscuro.webp">
  <img src=".github/readme/hero-skills-claro.webp" alt="Una skill en marcha: el usuario le pregunta a su IA qué tiene pendiente hoy; la IA llama a list_tasks en StellaDock y responde con lo que espera revisión">
</picture>

| Skill | Qué hace |
|---|---|
| [`cierre-de-mes`](skills/cierre-de-mes/SKILL.md) | Cierre de mes |
| [`cobranza-por-cobrar`](skills/cobranza-por-cobrar/SKILL.md) | Cobranza: lo que está por cobrar |
| [`flujo-de-caja-13-semanas`](skills/flujo-de-caja-13-semanas/SKILL.md) | Flujo de caja a 13 semanas |
| [`limpiar-gastos`](skills/limpiar-gastos/SKILL.md) | Limpiar gastos |
| [`paquete-para-el-contador`](skills/paquete-para-el-contador/SKILL.md) | Paquete para el contador |
| [`presupuesto-vs-real`](skills/presupuesto-vs-real/SKILL.md) | Presupuesto vs. real |
| [`rentabilidad-por-cliente`](skills/rentabilidad-por-cliente/SKILL.md) | Rentabilidad por cliente |
| [`salud-financiera-kpis`](skills/salud-financiera-kpis/SKILL.md) | Salud financiera: KPIs |
| [`resumen-del-dia`](skills/resumen-del-dia/SKILL.md) | Resumen del día |
| [`retomar-lo-del-agente`](skills/retomar-lo-del-agente/SKILL.md) | Retomar lo del agente |
| [`seguimiento-de-cliente`](skills/seguimiento-de-cliente/SKILL.md) | Seguimiento de cliente |

Cada skill es un lanzador corto: llama a `get_skill` en el servidor MCP de StellaDock y sigue las instrucciones vigentes, así que siempre usas la última versión. Las skills de finanzas necesitan el módulo de Finanzas activado en tu espacio.

Instalar las skills:

```bash
npx skills add stelladock/stelladock-skills
```

Plugin de Claude Code (conector MCP + skills):

```
/plugin marketplace add stelladock/stelladock-skills
/plugin install stelladock@stelladock
```

## Seguridad

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/bandeja-oscuro.webp">
  <img src=".github/readme/bandeja-claro.webp" alt="Pantalla de aprobaciones: el trabajo que proponen el equipo y los agentes de IA espera a que una persona lo apruebe o lo rechace">
</picture>

- Cada espacio está aislado en la base de datos y cada conexión tiene sus propios permisos (hay conexiones de solo lectura).
- Todo lo que hace tu IA queda registrado con el nombre de la conexión. Los espacios nuevos empiezan en *modo propuesta*: la IA prepara y una persona aprueba.
- Lo que sale de StellaDock (enviar un contrato a firmar, escribir a un cliente) siempre lo pulsa una persona.
- ¿Has encontrado una vulnerabilidad? Mira [SECURITY.md](SECURITY.md).

Web: https://stelladock.com · Soporte: support@stelladock.com
