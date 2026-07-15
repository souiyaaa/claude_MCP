# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This is a QA workspace, not a software project with a build system. It coordinates MCP-connected
tools (Playwright browser automation, Jira, Confluence) to support QA work: exploring an app,
generating tests, and tracking work against Jira tickets on the `idnmedia` Atlassian site.

## Structure

- `.claude/commands/` — workflow triggers (pengganti Kiro hooks). Saat ini: `test-from-ticket.md`.
- `rules/` — convention docs that guide QA work:
  - `requirement-testing-v3.md` — **canonical full testing flow** (dari atasan/Reza). Loaded
    on-demand oleh `/test-from-ticket`, BUKAN auto-load. Jangan edit isinya di luar adaptasi
    Claude Code — supaya gampang di-diff saat v4 keluar. Kalau butuh rule tambahan, tulis di
    file conventions di bawah, bukan di sini.
  - `jira-workflow.md` — how Jira tickets should be worked (supplement, milik kita)
  - `playwright-conventions.md` — Playwright test/authoring conventions (supplement)
  - `bms-api-conventions.md` — API conventions for the BMS system (supplement)
  - The three supplement files are **currently empty** — check them for content before starting
    related work, and if you define conventions while working, write them back here. Jangan
    duplikasi rule yang sudah ada di requirement-testing-v3.md.
- `templates/` — official Confluence report & Jira comment templates (HTML). Populate/refresh via
  "update template lokal" (fetch dari Confluence, page IDs di templates/README.md, lalu overwrite
  file lokal). JANGAN fetch dari Confluence tiap session — selalu pakai file lokal.
- `generated-tests/` — Playwright tests produced from exploration sessions. Currently empty.
- `explorations/` — scratch output from exploratory QA/browser sessions (gitignored). Currently empty.
- `notes` — freeform notes file. Currently empty.

No install/build/lint/test commands exist yet — there is no package.json or test runner in this repo.
When Playwright tests are added to `generated-tests/`, check for a package.json there (or add one) to
determine how to run them.

## MCP servers

Configured in `.mcp.json`:

- **playwright** (`@playwright/mcp`) — drives a real browser for exploring apps and generating tests.
- **jira** (`@aashari/mcp-server-atlassian-jira`) — reads/writes Jira issues.
- **confluence** (`@aashari/mcp-server-atlassian-confluence`) — reads/writes Confluence pages.

Jira & Confluence require **both** `ATLASSIAN_USER_EMAIL` and `ATLASSIAN_API_TOKEN` exported in the
shell that launches Claude Code (see `.env.example`). If Confluence/Jira calls return empty or 404
on everything, suspect missing env vars first — the servers fail silently without credentials, and
a session restart is required after exporting them.

## Primary workflow

Testing dari ticket SELALU via slash command:

    /test-from-ticket PLATREV-1234

Command tersebut memuat rules lengkap dari `rules/requirement-testing-v3.md`.
JANGAN improvisasi flow testing di luar rules tersebut.

## Standing rules

- Credentials dari env vars only — jangan pernah print password/token ke output, report, atau commit
- SEMUA testing di staging (sateklopo.com). JANGAN pernah hit production (idntimes.com / idn.app)
- "update template lokal" → fetch template dari Confluence → overwrite file di `templates/`
