# cleaning-quote-site

[**Pages**](#pages) | [**How it works**](#how-it-works) | [**Documentation**](#documentation) | [**FAQ**](#faq) | [**Contribution**](#contribution)

**cleaning-quote-site** is **a four-page demo website for a cleaning company, with an instant quote calculator**. It is a portfolio piece: the business, people and prices on it are fictional.

[![Status: planning](https://img.shields.io/badge/status-planning-lightgrey.svg)](#updates)
[![Type: static site](https://img.shields.io/badge/type-static%20site-blue.svg)](#how-it-works)

## Updates

- [2026/12/19] **Plan written.** Scope, schedule and the first decisions are in [docs/](docs/specs/README.md). The site is not built yet.

## Table of Contents

- [Pages](#pages)
- [How it works](#how-it-works)
- [Documentation](#documentation)
- [FAQ](#faq)
- [Contribution](#contribution)

## Pages

The planned pages are:

| Page | What it shows |
| --- | --- |
| Home | summary of the company and its services |
| Services | what each cleaning type covers, price table and FAQ |
| Quote | the instant quote calculator |
| Inquiry | the inquiry form, filled with the selected quote |

## How it works

This is the planned design.

- **No backend.** The site is static files only. Nothing a visitor types is sent or stored.
- **Built with [Astro](https://astro.build/).** Pages share components and are built into plain HTML.
- **Hosted on GitHub Pages.** The address will be added here after the first deployment.

The reasons, and the options that were turned down, are in the [decision records](docs/adr/README.md).

## Documentation

The project documents are in Korean. Start from [docs/specs/README.md](docs/specs/README.md).

| Document | Content |
| --- | --- |
| [Project plan](docs/specs/spmp/README.md) | scope, schedule, roles, risks and deliverables |
| [Quality assurance plan](docs/specs/sqap/README.md) | what is checked at the end of each stage |
| [Configuration management plan](docs/specs/scmp/README.md) | versions, branches and how changes are approved |
| [Decision records](docs/adr/README.md) | each decision and its alternatives |

## FAQ

### 1. Is this a real business?

No. It is a demo. Do not enter personal information.

### 2. How do I run it?

There is nothing to run yet. Setup steps will be added with the first page.

## Contribution

Bug reports and corrections are welcome as issues. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

No license has been chosen yet.
