# Ilia Dembrovskii

About two years in payment operations. First a crypto exchange service, where I processed crypto
payments and checked transactions on-chain. Then the finance team of an international online platform (L2):
stuck deposits and withdrawals, cases with payment providers, KYC/AML checks, payments that
didn't match the back office.

Most of it was manual work. Now I write scripts and bots for this kind of thing.
[reconcile-csv](https://github.com/dembrr/reconcile-csv), for example, does the PSP vs back office
check I used to do by hand.

I write code with Claude Code and Codex. I decide what gets built and how, read what they write,
test it and deploy it.

Before payments I did tech support at Ivideon (logs, SQL, Jira, Grafana) and worked as a client
manager at VTB Bank.

I live on Koh Samui, Thailand (UTC+7). Looking for a remote payment ops or L2 role, and I take
small freelance jobs too.

## What I take on

- Python scripts and CLIs: CSV/XLSX processing, reconciliations, parsers, API integrations
- Google Sheets and Apps Script: mailings, scheduled reports, data sync
- Telegram bots in Docker, running on my own server
- Small macOS menu bar apps (Swift, Tauri + Rust), mostly for myself

## How I work

Every project comes with a README that says how to run it. Secrets stay out of the code.
I deploy and check things myself before I hand them over.

**Stack:** Python, TypeScript, Apps Script, Swift · Docker, Linux VPS, Caddy · Git, GitHub · Claude Code, Codex

## Projects

**Demos** (made-up data):

| Repo | What it is |
|---|---|
| [reconcile-csv](https://github.com/dembrr/reconcile-csv) | Reconciles a PSP export against a back-office export: missing payments, wrong amounts, duplicates. CSV/XLSX report (Python) |
| [tg-leads-bot](https://github.com/dembrr/tg-leads-bot) | Telegram bot that collects leads into Google Sheets or SQLite and notifies an admin. aiogram 3, Docker Compose, runs on my VPS |
| [sheets-automation](https://github.com/dembrr/sheets-automation) | Google Apps Script: personalised emails with Drive attachments from a sheet, per-row statuses, daily report |

**Things I built and use myself:**

| Repo | What it is |
|---|---|
| [quasar](https://github.com/dembrr/quasar) | macOS clipboard history that masks API keys, cards and passwords and never writes them to disk (Tauri 2 + Rust) |
| [pulsar](https://github.com/dembrr/pulsar) | System monitor for the menu bar: CPU, temperature, RAM, disk, network (Tauri 2 + Rust) |
| [qorsar](https://github.com/dembrr/qorsar) | Quick Markdown notes on a global hotkey (Swift) |
| [claude-limits](https://github.com/dembrr/claude-limits) | Claude usage limits in the menu bar (Swift, one file) |

## Contact

ilushadembr@gmail.com
