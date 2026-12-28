<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/inr-logo-horizontal-blanc.svg">
    <img src="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/inr-logo-horizontal-couleur.svg" alt="Institut du Numérique Responsable" width="300">
  </picture>
</p>

🇫🇷 [Lire en français](README.md)

# Sustainable IT Architecture: guide and good practice sheets

[![Site: online](https://img.shields.io/badge/site-online-007c98?style=flat&logo=materialformkdocs&logoColor=white)](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/)
[![Published version](https://img.shields.io/github/v/release/Institut-du-Numerique-Responsable/architecture-informatique-responsable?style=flat&label=version&color=2b3a4a)](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable/releases)
[![Content: one guide and 20 sheets](https://img.shields.io/badge/content-guide%20%2B%2020%20sheets-2b3a4a?style=flat)](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/#les-fiches-par-theme)
[![Licence: CC BY-SA 4.0](https://img.shields.io/badge/licence-CC%20BY--SA%204.0-5f6b7a?style=flat&logo=creativecommons&logoColor=white)](LICENSE)

[![Deployment status](https://img.shields.io/github/actions/workflow/status/Institut-du-Numerique-Responsable/architecture-informatique-responsable/deploy.yml?branch=main&style=flat&label=deployment)](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable/actions/workflows/deploy.yml)
[![External links status](https://img.shields.io/github/actions/workflow/status/Institut-du-Numerique-Responsable/architecture-informatique-responsable/liens.yml?style=flat&label=external%20links)](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable/actions/workflows/liens.yml)
[![Last update](https://img.shields.io/github/last-commit/Institut-du-Numerique-Responsable/architecture-informatique-responsable/main?style=flat&label=last%20update&color=5f6b7a)](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable/commits/main)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-007c98?style=flat)](CONTRIBUTING.md)

[![Sustainable IT architecture: guide and 20 good practice sheets from the AIR working group, divided into six themes](docs/assets/img/og-bp-air.png)](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/)

**AIR** stands for **Architecture Informatique Responsable** (sustainable IT architecture). The **AIR Working Group** of the Institut du Numérique Responsable (INR / ISIT) collaborates here on a guide and 20 good practice sheets for designing and managing a sustainable information system. Each approved change updates the site in about 30 seconds.

**Read the guide:** <https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/>

**Vocabulary:** the INR's [Wiki du Numérique Responsable](https://fr.wiki.isit-europe.org/nr/Accueil) (sustainable IT wiki) defines the terms of the field, such as [sustainable IT](https://fr.wiki.isit-europe.org/nr/Num%C3%A9rique_Responsable), [eco-design](https://fr.wiki.isit-europe.org/nr/Ecoconception), [digital sobriety](https://fr.wiki.isit-europe.org/nr/Sobri%C3%A9t%C3%A9_Num%C3%A9rique) or the [3U rule](https://fr.wiki.isit-europe.org/nr/3U). The [guide's glossary](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/guide-unifie/#5-glossaire) links to it term by term.

## Table of contents

- [Content](#content)
- [Contributing](#contributing)
- [How publication works](#how-publication-works)
- [Repository structure](#repository-structure)
- [Search visibility](#search-visibility)
- [Citing this work](#citing-this-work)
- [Licence](#licence)

## Content

The [guide](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/guide-unifie/) lays the foundations: six pillars, the Kaya equation applied to information systems, a summary matrix, a toolbox and a glossary. The sheets then describe the workstreams, one by one.

| Theme | Sheets |
|---|---|
| **Governance and strategy** | [G1 Mandate](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/G1-mandat/) · [G2 Stakeholders](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/G2-parties-prenantes/) · [G3 Objectives and SDGs](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/G3-objectifs-odd/) · [G4 Roadmap](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/G4-feuille-de-route/) |
| **Measurement and assessment** | [M1 Assessment](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/M1-diagnostic/) · [M2 Steering and KPIs](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/M2-pilotage-kpi/) |
| **Sober design** | [C1 Eco-design of services](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/C1-eco-conception-services/) · [C2 Data life cycle](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/C2-cycle-vie-donnees/) · [C3 Sober AI](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/C3-ia-sobre/) · [C4 Integration debt](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/C4-dette-integration/) · [C5 Accessibility](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/C5-accessibilite/) · [C6 Autonomous agents](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/C6-agents-autonomes/) (new for 2027) · [C7 Applications created by prompt](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/C7-applications-par-prompt/) (new for 2027) |
| **Infrastructure and hardware** | [I1 Infrastructure and environments](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/I1-infrastructures/) · [I2 Responsible procurement](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/I2-achats-responsables/) · [I3 Resilience and sobriety](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/I3-resilience/) |
| **Value chain** | [V1 Stakeholder maturity](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/V1-maturite-parties-prenantes/) · [V2 Sovereignty and reversibility](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/V2-souverainete/) |
| **Deployment and promotion** | [D1 Compliance](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/D1-conformite/) · [D2 Communicating and promoting](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/D2-communiquer-valoriser/) |

All 20 sheets currently have the status `brouillon` (draft): the working group publishes them openly before validating them, and the site says so in a banner at the top of the page.

## Contributing

You write Markdown in your browser, with nothing to install:

1. Open a sheet in [`docs/fiches/`](docs/fiches/) and click the pencil ("Edit this file").
2. Edit the text, keeping the sections of the template.
3. Click "Commit changes", then choose "Create a new branch and start a pull request".
4. Another member of the working group reviews and approves your proposal.
5. After the merge, the site updates itself.

The [CONTRIBUTING.md](CONTRIBUTING.md) guide covers the rest: creating a sheet, filling in its header, adding a diagram, working locally with Git, or contributing without Git.

To report an error without correcting it yourself, [open an issue](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable/issues/new/choose).

## How publication works

```mermaid
flowchart LR
    A["You edit a sheet<br>(Markdown)"] --> B["Pull request<br>reviewed by a member"]
    B --> C["Merge into main"]
    C --> D["GitHub Actions builds the site,<br>GitHub Pages publishes it"]
```

| Component | Role |
|---|---|
| **Markdown** (`docs/`) | The content written by the working group, the site's only source. |
| **MkDocs** and the **Material** theme | Turn the Markdown into a site: menu, search, light or dark theme. |
| **`mkdocs.yml`** | Sets the title, the navigation by theme and the options. |
| **GitHub Actions** (`deploy.yml`) | Builds the site on each pull request, then deploys it on each merge into `main`. |
| **GitHub Pages** | Hosts the public site. |

The `main` branch is protected: every change goes through a pull request, and another member must approve it before the merge. The `build` check runs `mkdocs build --strict` on each pull request and reports broken internal links.

A second workflow, `liens.yml`, tests the external links on the 1<sup>st</sup> of each month and opens an issue if it finds a dead one.

## Repository structure

```
architecture-informatique-responsable/
├── docs/                         # all the site content
│   ├── index.md                  # home page
│   ├── guide-unifie.md           # the guide: foundations, matrix, tools, glossary
│   ├── contributeurs.md          # working group authors and speakers
│   ├── fiches/                   # one sheet per file, from G1 to D2
│   ├── assets/
│   │   ├── img/                  # diagrams (SVG), images (WebP), logos, sharing image
│   │   └── extra.css             # site styles
│   ├── robots.txt                # instructions for indexing robots
│   ├── eb88…d2.txt               # IndexNow key (do not delete)
│   └── google0e77…04a.html       # Google Search Console validation (do not delete)
├── overrides/                    # theme overrides
│   ├── main.html                 # status banner, sharing tags, JSON-LD
│   └── partials/copyright.html   # footer and logos
├── hooks/llms.py                 # generates llms.txt and llms-full.txt at build time
├── outils/image-partage/         # HTML source of the sharing image
├── TEMPLATE-fiche.md             # template to copy to create a sheet
├── mkdocs.yml                    # configuration and navigation
├── requirements.txt              # Python dependencies, pinned versions
├── CONTRIBUTING.md               # contribution guide
├── SECURITY.md                   # reporting a vulnerability
├── CITATION.cff                  # citation metadata
├── LICENSE                       # CC BY-SA 4.0
└── .github/
    ├── workflows/deploy.yml      # build and deployment
    ├── workflows/liens.yml       # monthly check of external links
    ├── CODEOWNERS                # default reviewers
    ├── PULL_REQUEST_TEMPLATE.md
    └── ISSUE_TEMPLATE/fiche.md
```

## Search visibility

The content is under the CC BY-SA licence, which requires crediting the INR. The site therefore helps search engines and AI assistants find it and attribute it.

| Mechanism | Location | Role |
|---|---|---|
| Description of each page | `description:` in the header | Gives each page its own summary in search results. |
| Open Graph and Twitter Card | `overrides/main.html` | Display a preview when a link is shared. The image is `docs/assets/img/og-bp-air.png`. |
| JSON-LD schema.org | `overrides/main.html` | Declares the INR as publisher, and each sheet as a `TechArticle` with its licence and date. |
| `llms.txt` and `llms-full.txt` | generated by `hooks/llms.py` | Provide AI assistants with an index and the full text, in the [llmstxt.org](https://llmstxt.org) format. |
| `sitemap.xml` | generated by MkDocs | Lists the site's 23 pages. It is declared in Google Search Console. |
| IndexNow | key in `docs/` | Notifies Bing and partner search engines of changed pages. |
| `CITATION.cff` | repository root | Provides the citation that GitHub displays under "Cite this repository". |

When you create a sheet, you have only one field to fill in for search visibility: `description:`, a sentence of 150 to 160 characters. MkDocs generates the rest at each build.

The `docs/robots.txt` file is published at `/architecture-informatique-responsable/robots.txt`. Robots read this file only at the root of a domain: on GitHub Pages, it serves as a statement of intent and has no technical effect.

## Citing this work

GitHub offers the citation in the "Cite this repository" menu, based on [`CITATION.cff`](CITATION.cff). As text:

> Institut du Numérique Responsable, Groupe de Travail AIR. *Architecture Informatique Responsable : guide et fiches de bonnes pratiques* (Sustainable IT Architecture: guide and good practice sheets), version 1.1.0, 2026. <https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/>

The [Contributors](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/contributeurs/) page names the people who wrote and reviewed this content.

## Licence

The content of the repository (guide, sheets, diagrams) is published under the [Creative Commons Attribution-ShareAlike 4.0 International licence (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.fr).

You may share and adapt it, including for commercial use, under two conditions:

- **Attribution**: credit "Institut du Numérique Responsable / ISIT, Groupe de Travail AIR" and indicate your changes.
- **ShareAlike**: distribute any derivative work under the same licence.

The content derives from INR/ISIT publications already under CC BY-SA 4.0, and this licence extends to derivative works. By contributing, you agree to distribute your contribution under this licence.

---

*This content merges the Livre Blanc AIR (AIR White Paper, INR, 2024), the Guide des Bonnes Pratiques AIR (AIR Good Practice Guide, 2026) and the Guide d'évaluation de la maturité NR des parties prenantes (Guide to assessing the sustainable IT maturity of stakeholders, INR/ISIT, 2024).*
