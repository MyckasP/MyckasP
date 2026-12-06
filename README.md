<div align="center">
  <picture>
    <source media="(max-width: 1100px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MyckasP/MyckasP/main/assets/banner-dark-mobile.svg">
    <source media="(max-width: 1100px) and (prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/MyckasP/MyckasP/main/assets/banner-light-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MyckasP/MyckasP/main/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/MyckasP/MyckasP/main/assets/banner-light.svg">
    <img src="https://raw.githubusercontent.com/MyckasP/MyckasP/main/assets/banner-dark.svg" alt="Mickas — I build tools for the agent era" width="100%">
  </picture>
</div>

<br />

I'm **Mickas**, a self-taught developer in Denmark. I build small, sharp tools for the AI agent stack — mostly the part between *"this looks useful"* and *"okay, run it."*

**Currently:** [agent-permit](https://github.com/MyckasP/agent-permit) — install a skill, get the receipt first.

---

## agent-permit

AI agent skills and MCP servers are installed with one line, usually copied from a marketplace, a Discord message or a random README. That line often gets less review than an `npm` dependency — but a skill is instructions plus scripts, and it runs with **your** permissions.

[**agent-permit**](https://github.com/MyckasP/agent-permit) reads the skill first and grades what it can actually do — run shell commands, reach the network, read credentials, delete files, phone home — before any of it runs.

```bash
npx @myckasp/agent-permit ./my-skill
```

<div align="center">
  <a href="https://github.com/MyckasP/agent-permit"><img alt="agent-permit source" src="https://img.shields.io/badge/source-agent--permit-ff5f6d?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://myckasp.github.io/agent-permit/receipt.html"><img alt="Example receipt" src="https://img.shields.io/badge/example-receipt-0b0f17?style=flat-square&logo=html5&logoColor=white"></a>
  <a href="https://github.com/MyckasP/agent-permit/blob/main/docs/mcp-setup-scan.md"><img alt="MCP setup scan" src="https://img.shields.io/badge/read-MCP_setup_scan-0b0f17?style=flat-square&logo=readme&logoColor=white"></a>
</div>

<br />

> **8 of 40** repos tagged `mcp-server` pipe a remote script into a shell.
> **0 of the 14** one-line `npx`/`uvx` installs pin a version.

I scanned all 40. [Here's the data →](https://github.com/MyckasP/agent-permit/blob/main/docs/mcp-setup-scan.md)

---

## Aster Client

Not everything I ship is a library. [**Aster Client**](https://aster.flyfiles.one) is a free Minecraft launcher: every version Mojang ships, Forge, NeoForge, Fabric, Quilt and OptiFine, CurseForge and Modrinth built in, and each instance keeps its own mods and Java.

Windows today, macOS and Linux on the way. Closed source, no ads, no paid tier.

<div align="center">
  <a href="https://aster.flyfiles.one"><img alt="Download Aster Client" src="https://img.shields.io/badge/download-Aster_Client-62B47A?style=flat-square&logo=minecraft&logoColor=white"></a>
  <a href="https://aster.flyfiles.one"><img alt="Aster Client website" src="https://img.shields.io/badge/site-aster.flyfiles.one-0b0f17?style=flat-square&logo=googlechrome&logoColor=white"></a>
</div>

---

## How I build

- **Receipts over trust.** A tool should show what it can do before it runs: a grade, the exact lines, no upload.
- **Zero dependencies, zero telemetry.** If auditing your machine needs an account, something is backwards.
- **Small enough to read.** The best security tool is the one you can finish reading in one sitting.

## Toolbox

<div align="center">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-0b0f17?style=flat-square&logo=javascript&logoColor=F7DF1E">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-0b0f17?style=flat-square&logo=typescript&logoColor=3178C6">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-0b0f17?style=flat-square&logo=nodedotjs&logoColor=5FA04E">
  <img alt="React" src="https://img.shields.io/badge/React-0b0f17?style=flat-square&logo=react&logoColor=61DAFB">
  <img alt="PHP" src="https://img.shields.io/badge/PHP-0b0f17?style=flat-square&logo=php&logoColor=777BB4">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-0b0f17?style=flat-square&logo=tailwindcss&logoColor=38BDF8">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-0b0f17?style=flat-square&logo=docker&logoColor=2496ED">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-0b0f17?style=flat-square&logo=linux&logoColor=FCC624">
</div>

## Background

A lot of my earlier code went into game-server infrastructure — hosting panels, Pterodactyl themes, and the unglamorous glue that keeps a Minecraft community online. These days I'd rather build the small tool that removes a whole category of doubt.

## Elsewhere

Denmark · [GitHub](https://github.com/MyckasP) · [Email](mailto:mickas@outlook.dk)

<br />

<div align="center">
  <sub>Building in public. Say hi if you're working on something sharp.</sub>
</div>
