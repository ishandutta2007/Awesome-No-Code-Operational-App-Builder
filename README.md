![Awesome No-Code Operational App Builders](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/bagge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-No-Code-Operational-App-Builder

## 🧩 Top No-Code Operational App Builder Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Internal Tool Builders, Visual App Platforms & Self-Hosted Low-Code Frameworks*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **No-Code Operational App Builders**. These tools let operations teams, engineers, and citizen developers assemble internal tools—admin panels, dashboards, approval workflows, and CRUD apps—by dragging widgets, connecting data sources, and writing minimal code, rather than spinning up a full React project for every operational screen.



**Examples** include Palantir Workshop, Retool, Appsmith, ToolJet, Budibase, Bubble, Glide, Softr, Microsoft Power Apps, Appian, OutSystems, Mendix, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **strong open-source presence**, led by **Appsmith**, **ToolJet**, and **Budibase**—all three genuinely free to self-host, all with managed cloud tiers, and all having crossed 20,000 GitHub stars . **Appsmith** is the developer-first choice with full code transparency (Apache 2.0) and Git-native workflows . **ToolJet** leads on AI-native building with per-builder-only pricing and MCP support for Claude Code, Codex, and Cursor . **Budibase** differentiates with an integrated database and auto-CRUD for speed-to-value . **Baserow** and **NocoDB** serve the adjacent no-code database space—Airtable alternatives that also build apps, workflows, and dashboards . The gap versus SaaS is **component library depth**—Retool's admin grid with inline editing and frozen columns is still smoother than any open-source option .



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📚 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global low-code/no-code application development platform market is estimated at **$26B–$45B in 2026** (growing ~19% YoY). The sector exhibits **hybrid/medium concentration**: it is top-heavy at the enterprise tier—led by bundled tech giants like Microsoft (Power Apps), Salesforce, and ServiceNow—while remaining **moderately fragmented** across the long tail of independent, specialized, and open-source operational app builders.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Power Apps](https://powerapps.microsoft.com/)** | Microsoft's low-code app platform within the Power Platform ecosystem; best for M365/Azure-centric orgs. | **$20/user/mo** (Power Apps Premium, annual) or **$10/active user/app/mo** (Pay-as-you-go) | **30-day free trial** (full platform + Dataverse) + **Free Developer Plan** (3 dev environments, 750 Power Automate runs/mo, non-production only) | **~$3.36T–$3.4T** market cap (~$331.8B FY26 revenue) |
| **[Palantir Workshop](https://www.palantir.com/)** | Operational app builder natively bound to the Foundry Ontology; fast widget snapping, limited customization. | **~$250,000+/year** (enterprise platform contracts typically $250k–$1M+/yr) | **Free Developer / AIP Sandbox** via Palantir Learn (learning & capability testing only; no free production tier) | **~$430B–$490B** market cap (~$4.48B FY25 revenue) |
| **[OutSystems](https://www.outsystems.com/)** | Enterprise low-code platform for building and deploying high-performance business applications. | **~$36,300/year** (ODC Base tier starting entry point) | **Free Personal Edition**: 100 internal users, 8 concurrent apps/workflows, 1 GB DB storage, no production environment | **$9.5B** valuation (Series F; >$100M+ ARR) |
| **[Appian](https://www.appian.com/)** | Enterprise low-code automation platform—process automation, AI, and case management. | **$75/user/mo** (Standard) / enterprise quote-based for production tiers | **Free Community Edition**: unlimited-time personal cloud dev environment for learning, testing, and certification prep (non-production) | **~$3.9B** market cap (~$726.9M FY25 revenue) |
| **[Retool](https://retool.com/)** | The incumbent internal-tools platform with the deepest component library; battle-tested connectors. | **$10/Standard User/mo** (Team, annual) / **$50/Standard User/mo** (Business, annual) | **Free forever**: up to 5 users, unlimited web/mobile apps, 500 workflow runs/mo, 5 GB storage, ~250 AI credits/mo | **$3.2B** valuation (~$120M ARR) |
| **[Bubble](https://bubble.io/)** | Full no-code application builder—databases, user auth, workflows, and APIs. | **$29–$32/mo** (Starter Web-only, annual; 175k WUs/mo) or **$59/mo** (Web+Mobile) | **Free forever**: 50,000 Workload Units/mo, 1 app editor, `bubbleapps.io` subdomain only (no custom domain) | **~$1.7B–$2B** est. valuation (~$74M–$87M est. revenue) |
| **[Mendix](https://www.mendix.com/)** | Low-code application development platform—multi-persona collaboration and cloud deployment. | **$1,090/mo** (Standard, single app) or **$2,725/mo** (Unlimited Apps) | **Free forever**: local dev (Studio Pro) + limited shared Mendix Cloud environment; excludes private marketplaces & enterprise cloud | **$730M** acquisition valuation (€0.6B by Siemens in 2018) |
| **[Glide](https://www.glideapps.com/)** | No-code app builder from spreadsheets—turns Google Sheets or Glide Tables into mobile and web apps. | **$19–$25/mo** (Explorer: 1 published app, 100 personal users, 250 updates/mo) | **Free forever**: 1 editor, 10 personal users, 25,000 rows (Glide Tables), 0 external updates/mo, cannot publish externally | **~$400M** valuation (~$42M ARR) |
| **[Softr](https://www.softr.io/)** | No-code portal and web app builder on Airtable and Google Sheets—client portals and internal tools. | **$49/mo** (Basic, annual) | **Free forever**: unlimited apps (`softr.app` domain), 3 builders, 5 app users, 5,000 DB records, 500 workflow actions/mo, 5 AI credits/mo | **~$54M** valuation (~$719K+ est. ARR) |



## 🛠️ Open-Source GitHub Projects

- **[NocoDB](https://github.com/nocodb/nocodb)** [![GitHub Repo stars](https://img.shields.io/github/stars/nocodb/nocodb?style=social&color=white)](https://github.com/nocodb/nocodb/stargazers)  
  **Full workspace platform and Airtable alternative you can run yourself**—tables, views, Apps, classic apps, Workflows, Scripts, Dashboards, NocoDocs, Sync, and NocoAI. **Licensing**: since January 2026 under **Sustainable Use License** (fair-code)—source public, free to self-host and modify; commercial resale has rules. **Enterprise-grade access control**: record-level security across nested team hierarchy. **Best for**: teams moving off Airtable wanting apps to come with them, or outgrowing spreadsheets while keeping data on their own infrastructure.

- **[Appsmith](https://github.com/appsmithorg/appsmith)** [![GitHub Repo stars](https://img.shields.io/github/stars/appsmithorg/appsmith?style=social&color=white)](https://github.com/appsmithorg/appsmith/stargazers)  
  **Strongest open-source Retool alternative for developers wanting full code transparency and free self-hosting**. **Codebase**: entirely on GitHub, Apache 2.0—audit every line. **Git-native**: direct integration with GitHub, GitLab, and Bitbucket for real version control. **Self-hosting**: community edition deploys on your infrastructure at no cost, **unlimited users**. **Connectors**: 25+ databases and any API. **Cons**: **client-side JavaScript only, no built-in server-side runner**. **Cloud**: free up to 5 users; paid plans from **$15/user/month**. **Best for**: engineering teams wanting open-source control and self-hosting for compliance or cost.

- **[ToolJet](https://github.com/ToolJet/ToolJet)** [![GitHub Repo stars](https://img.shields.io/github/stars/ToolJet/ToolJet?style=social&color=white)](https://github.com/ToolJet/ToolJet/stargazers)  
  **Best open-source Retool alternative for AI-native building with per-builder-only pricing**. **License**: AGPL-3.0. **Pricing model**: bills **per builder with no charge for end users**—costs stay predictable as adoption grows. **AI-native**: AI agent layer treats agentic workflows as first-class capability; **MCP support** for Claude Code, Codex, and Cursor. **Deployment**: air-gapped deployment supported for regulated teams. **Cloud**: paid plans start at **$99/builder monthly**. **Best for**: teams wanting an AI-native open-source option with Python and JS logic.

- **[Directus](https://github.com/directus/directus)** [![GitHub Repo stars](https://img.shields.io/github/stars/directus/directus?style=social&color=white)](https://github.com/directus/directus/stargazers)  
  **Open data platform & headless CMS** that wraps any SQL database with an instant REST/GraphQL API and a no-code Data Studio for internal apps, dashboards, and workflows. **Best for**: teams wanting a clean no-code admin/operational UI directly on top of existing SQL databases.

- **[Refine](https://github.com/refinedev/refine)** [![GitHub Repo stars](https://img.shields.io/github/stars/refinedev/refine?style=social&color=white)](https://github.com/refinedev/refine/stargazers)  
  **React-based meta-framework for building internal tools, admin panels, and CRUD apps** with headless architecture and out-of-the-box connectors (REST, GraphQL, Supabase, Airtable). **Best for**: engineering teams who want code-first flexibility with rapid internal-tool scaffolding.

- **[Budibase](https://github.com/Budibase/budibase)** [![GitHub Repo stars](https://img.shields.io/github/stars/Budibase/budibase?style=social&color=white)](https://github.com/Budibase/budibase/stargazers)  
  **Speed-to-CRUD with an integrated database and automation**. **Differentiator**: **built-in database** plus external connections—SQL, NoSQL, REST APIs. **Capabilities**: auto-CRUD generation, workflow automation, app builder with responsive components. **Self-hosted or cloud**: free and open-source to self-host; cloud from **$50/creator/month** with **unlimited end users**. **Best for**: teams where speed-to-CRUD matters and you want unlimited end users without per-seat math.

- **[Windmill](https://github.com/windmill-labs/windmill)** [![GitHub Repo stars](https://img.shields.io/github/stars/windmill-labs/windmill?style=social&color=white)](https://github.com/windmill-labs/windmill/stargazers)  
  **Open-source developer platform for internal tools, workflows, and AI agents**—turn Python, TypeScript, Go, Bash, and SQL scripts into auto-generated UIs and scheduled/event-driven workflows. **Best for**: engineering and ops teams wanting code-first internal apps with instant UI generation.

- **[Baserow](https://github.com/bramw/baserow)** [![GitHub Repo stars](https://img.shields.io/github/stars/bramw/baserow?style=social&color=white)](https://github.com/bramw/baserow/stargazers)  
  **Open-source no-code database and application builder**—a self-hostable Airtable alternative with stronger AI and governance controls. **Modules**: **Database Builder**, **Application Builder** (custom apps, portals, dashboards), **Baserow AI**. **Governance**: role-based permissions, audit logs, snapshots/backups, SSO. **Best for**: teams wanting an open-source Airtable alternative with database management, APIs, automation, and self-hosting.



### Additional Strong Open-Source Options



- **Appsmith Community** — unlimited users on self-hosted community edition; cloud free up to 5 users .

- **ToolJet MCP** — governed MCP tools and app-builder skill for building ToolJet apps end-to-end via AI assistants .

- **Budibase MCP Server** — AI-powered access to create databases, automation workflows, and apps through natural language .



**Frameworks for building custom systems**: For **developer-first open-source with full code transparency and Git-native workflows**, **Appsmith** provides Apache 2.0 code, unlimited self-hosted users, and 25+ database connectors . For **AI-native building with per-builder pricing and MCP support**, **ToolJet** offers Python/JS logic and air-gapped deployment . For **speed-to-CRUD with an integrated database and unlimited end users**, **Budibase** provides auto-CRUD generation and workflow automation . For **an open-source Airtable alternative with governance and AI**, **Baserow** offers Database Builder, Application Builder, and Baserow AI with SOC 2/GDPR support . For **a full workspace with record-level security**, **NocoDB** provides tables, views, apps, workflows, and NocoAI under a fair-code license . **No open-source project matches Retool's component library depth**—complex admin grids with inline editing, frozen columns, and column filters are still smoother in Retool .



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Open-source vs. managed trade-offs are real**: All three major OSS options (Appsmith, ToolJet, Budibase) are genuinely free to self-host, but **you own the upgrade cycle**—platform teams patch CVEs, run migrations, and handle backups. Budget **2–4 hours of SRE time per month per OSS instance**, more on Kubernetes .

- **Component library depth favors Retool**: A complex admin grid with inline editing, frozen columns, and column filters is still smoother in Retool than in any open-source alternative .

- **Non-developers struggle in OSS**: ToolJet and Appsmith expect you to write JavaScript for non-trivial logic—a non-developer ops manager will struggle in a way they would not on Retool or Zoho Creator .

- **Palantir Workshop has a customization ceiling**: Preset widget behavior is an intentional design decision—when you need behavior outside the widget set, moving to **Slate** (code-based builder) is often faster than repeating workarounds . Workshop cannot connect directly to arbitrary databases outside Foundry—it is natively bound to the Ontology .

- **Licensing varies**: Appsmith is **Apache 2.0** ; ToolJet is **AGPL-3.0** ; Budibase uses "Other" license ; NocoDB moved from AGPL-3.0 to **Sustainable Use License** (fair-code) in January 2026 . AGPL may have implications for hosted service distribution.



## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-No-Code-Operational-App-Builder&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-No-Code-Operational-App-Builder&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-No-Code-Operational-App-Builder&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-No-Code-Operational-App-Builder&type=date&legend=top-left)

## 💖 Support

Thank you for exploring this curated list! If you found it helpful, please consider **starring ⭐**, **forking 🍴**, and **sharing 📢** this repository with others.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

**Made for operations leaders, platform engineers, and developers evaluating no-code operational app builder infrastructure.**  
Let's make app builder choices more open, trade-off-aware, and honestly scoped.
