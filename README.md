# Paul Hardebeck · Portfolio

**Live site:** https://paulhardebeck-svg.github.io

Case studies of the Claude automations I've built: MCP servers, RAG search, multi-agent workflows, and reporting pipelines. Each one covers the problem, what I built, what broke, and the result.

## Why there's no code for the work projects

The professional projects were built for a former employer, so the code stays with them. The case studies describe what each tool did and how it was put together, with client details generalized. I'm happy to walk through any of them in detail.

## How this site was built

- **Built with Claude Code.** I wrote the brief and the content, and Claude Code handled the build. I reviewed every change before committing.
- **Plain HTML and CSS.** No framework or build step. It's one page that loads fast and runs as-is on GitHub Pages.
- **Structured for reuse.** Each project is a self-contained card with the same four fields, so adding a new build means copying one block.

## Projects on the site

| # | Project | Type | Stack |
|---|---------|------|-------|
| 01 | Ticket-to-Integration Automation | Professional | Claude, MCP, Freshdesk API, Ringba API, Python |
| 02 | Change Request Knowledge Search | Professional | Claude, MCP, RAG, embeddings, SQLite |
| 03 | Automated Reporting Pipelines | Professional | Claude, ETL, Freshdesk API, Python |
| 04 | Ad Operations MCP Toolkit | Professional | Claude, MCP, REST APIs, Slack |
| 05 | Career Coach & Resume Assistant | Personal | Claude, custom skill |
| 06 | Meal Planner → Grocery Cart | Personal | Claude, open-source Kroger MCP, Google Calendar |
| 07 | Fantasy Football Team Optimizer | Personal | Claude, open-source NFL stats MCP |
| 08 | Kitchen Dashboard | Personal | Claude Code, React, Vite, GitHub Actions, GitHub Pages |

## Updating the site

- **New project:** copy one `<article class="card project">` block in `index.html`, change the text and number, and set `data-type="pro"` or `data-type="personal"`.
- **Screenshots:** add images to `/images` and place an `<img>` inside the card.
- Commit to `main` and GitHub Pages republishes in about a minute.

## Contact

[LinkedIn](https://www.linkedin.com/in/paul-hardebeck-baa00220) · bigpaulyllc@gmail.com
