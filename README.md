# Awesome-No-Code-Operational-App-Builder

# Top No-Code Operational App Builder Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Internal Tool Builders, Visual App Platforms & Self-Hosted Low-Code Frameworks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **No-Code Operational App Builders**. These tools let operations teams, engineers, and citizen developers assemble internal tools—admin panels, dashboards, approval workflows, and CRUD apps—by dragging widgets, connecting data sources, and writing minimal code, rather than spinning up a full React project for every operational screen.

**Examples** include Palantir Workshop, Retool, Appsmith, ToolJet, Budibase, Bubble, Glide, Softr, Microsoft Power Apps, Appian, OutSystems, Mendix, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence**, led by **Appsmith**, **ToolJet**, and **Budibase**—all three genuinely free to self-host, all with managed cloud tiers, and all having crossed 20,000 GitHub stars . **Appsmith** is the developer-first choice with full code transparency (Apache 2.0) and Git-native workflows . **ToolJet** leads on AI-native building with per-builder-only pricing and MCP support for Claude Code, Codex, and Cursor . **Budibase** differentiates with an integrated database and auto-CRUD for speed-to-value . **Baserow** and **NocoDB** serve the adjacent no-code database space—Airtable alternatives that also build apps, workflows, and dashboards . The gap versus SaaS is **component library depth**—Retool's admin grid with inline editing and frozen columns is still smoother than any open-source option .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Workshop](https://www.palantir.com/)**  
  **Operational app builder natively bound to the Foundry Ontology**—Object Types and Link Types, not arbitrary databases . **Strength**: snap pre-made widgets together via variables and get a working operational screen fast . **Customization ceiling**: a Foundry developer noted "The Workshop application could be improved because it is not very customizable" . A retail engineer recalled widgets they wanted to modify being refused as a "design decision" . **Workaround**: move to **Slate** (Palantir's code-based builder) when you need behavior outside preset widgets . **Best for**: Foundry customers building operational screens on top of the Ontology—accepting the widget set as designed.

- **[Retool](https://retool.com/)**  
  **The incumbent internal-tools platform**—deepest component library in the category: tables, forms, charts, file uploads, query builders, mobile, workflows . **Connectors**: battle-tested Postgres, Snowflake, MongoDB, REST . **Pricing (2026)**: Free up to 5 users with caps; Team **$10/Standard User/month** (annual); Business **$50/Standard User/month** (annual); Enterprise custom. End users bundled in packs . **Cost scaling hurts**: 20 builders on Business = **$12k/year**; 50 = **$30k/year**; 100 = **$60k/year** . **Vendor lock-in**: apps are not portable—leaving means rebuilding . **Best for**: teams under 20 builders shipping a new internal tool every week or two, without an in-house React team .

- **[Microsoft Power Apps](https://powerapps.microsoft.com/)**  
  **Microsoft's low-code app platform** within the Power Platform ecosystem. **Best for**: Microsoft 365/Azure-centric organizations wanting apps integrated with SharePoint, Teams, and Dataverse.

- **[Bubble](https://bubble.io/)**  
  **Full no-code application builder**—databases, user auth, workflows, and APIs. **Best for**: founders and teams building web apps and portals without engineering resources.

- **[Glide](https://www.glideapps.com/)**  
  **No-code app builder from spreadsheets**—turns Google Sheets or Glide Tables into mobile and web apps. **Best for**: internal tools and simple customer-facing apps built from existing spreadsheet data.

- **[Softr](https://www.softr.io/)**  
  **No-code portal and web app builder** on Airtable and Google Sheets—client portals, internal tools, membership sites. **Best for**: businesses wanting portals and client-facing apps without code.

- **[Appian](https://www.appian.com/)**  
  **Enterprise low-code automation platform**—process automation, AI, and case management. **Best for**: large enterprises needing governed process automation with low-code tooling.

- **[OutSystems](https://www.outsystems.com/)**  
  **Enterprise low-code platform** for building and deploying business applications. **Best for**: enterprises needing high-performance applications with low-code development.

- **[Mendix](https://www.mendix.com/)**  
  **Low-code application development platform**—multi-persona collaboration, cloud deployment. **Best for**: enterprises wanting low-code with strong governance and multi-developer workflows.

## Open-Source GitHub Projects

- **[Appsmith](https://github.com/appsmithorg/appsmith)**  
  **Strongest open-source Retool alternative for developers wanting full code transparency and free self-hosting** . **Codebase**: entirely on GitHub with **38K+ stars**, Apache 2.0—audit every line . **Git-native**: direct integration with GitHub, GitLab, and Bitbucket for real version control . **Self-hosting**: community edition deploys on your infrastructure at no cost, **unlimited users** . **Connectors**: 25+ databases and any API . **Cons**: **client-side JavaScript only, no built-in server-side runner**—non-engineers struggle since everything routes through JavaScript . **Cloud**: free up to 5 users; paid plans from **$15/user/month** . **Best for**: engineering teams wanting open-source control and self-hosting for compliance or cost .

- **[ToolJet](https://github.com/ToolJet/ToolJet)**  
  **Best open-source Retool alternative for AI-native building with per-builder-only pricing** . **Scale**: **41K+ GitHub stars**, AGPL-3.0 . **Pricing model**: bills **per builder with no charge for end users**—costs stay predictable as adoption grows . **AI-native**: AI agent layer treats agentic workflows as first-class capability; **MCP support** for Claude Code, Codex, and Cursor . **Deployment**: air-gapped deployment supported for regulated teams . **Cons**: fewer templates than Retool out of the box; newer than Appsmith with a smaller community . **Cloud**: paid plans start at **$99/builder monthly** . **Best for**: teams wanting the most actively developed AI-native open-source option, with Python and JS logic .

- **[Budibase](https://github.com/Budibase/budibase)**  
  **Speed-to-CRUD with an integrated database and automation** . **Differentiator**: **built-in database** plus external connections—SQL, NoSQL, REST APIs . **Capabilities**: auto-CRUD generation, workflow automation, app builder with responsive components . **Health**: **72/100 Healthy**—20 active maintainers with merge rights, contributors across 177 companies, median response 5 days . **Self-hosted or cloud**: free and open-source to self-host; cloud from **$50/creator/month** with **unlimited end users** . **Cons**: component library depth trails Retool for complex admin grids . **Best for**: teams where speed-to-CRUD matters more than depth and you want unlimited end users without per-seat math .

- **[Baserow](https://github.com/bramw/baserow)**  
  **Open-source no-code database and application builder**—a self-hostable Airtable alternative with stronger AI and governance controls . **Modules**: **Database Builder** (relational database with spreadsheet simplicity, 30+ field types), **Application Builder** (custom apps, portals, dashboards), **Baserow AI** (build databases/forms/views in plain language) . **Governance**: role-based permissions, audit logs, snapshots/backups, SSO; supports SOC 2, GDPR, HIPAA-ready deployments, data residency through self-hosting . **Developer-friendly**: REST API, real-time webhooks, plugin ecosystem, full self-hosting . **Best for**: teams wanting an open-source Airtable alternative with database management, APIs, automation, and self-hosting .

- **[NocoDB](https://github.com/nocodb/nocodb)**  
  **Full workspace platform and Airtable alternative you can run yourself**—tables, views, Apps, classic apps, Workflows, Scripts, Dashboards, NocoDocs, Sync, and NocoAI . **Licensing**: since January 2026 under **Sustainable Use License** (fair-code)—source public, free to self-host and modify; commercial resale has rules . **Enterprise-grade access control**: record-level security across nested team hierarchy . **Best for**: teams moving off Airtable wanting apps to come with them, or outgrowing spreadsheets while keeping data on their own infrastructure .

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

---

**Made for operations leaders, platform engineers, and developers evaluating no-code operational app builder infrastructure.**  
Let's make app builder choices more open, trade-off-aware, and honestly scoped.
