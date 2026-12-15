# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the **GitHub Wiki** for the `atc-kusto` project: a .NET library for running Kusto (Azure Data Explorer) queries and commands, ingesting data, and a CLI tool (`atc-kusto`).

This wiki repository contains **documentation pages only** (markdown files). The source code lives in the main repository: https://github.com/atc-net/atc-kusto. The main repository's `README.md` is the reference the wiki pages are based on; keep the two consistent.

## Wiki Structure

| File | Purpose |
|------|---------|
| `Home.md` | Landing page with features and a quick start |
| `_Sidebar.md` | Navigation sidebar (GitHub wiki convention) |
| `Getting-Started-*.md` | Setup tutorials (Basic, CLI) |
| `Upgrading-to-v5.md` | Breaking changes from 4.x |
| `Upgrading-to-v4.md` | Breaking changes from 3.x |
| `Working-with-*.md` | Feature documentation (Configuration, Queries, Paging, Streaming, Ingestion, Retries, Cancellation, …) |
| `API-Reference.md` | Public types and signatures |
| `Analyzer-Rules.md` | ATCK301–ATCK309 diagnostic reference |
| `Samples.md` | The runnable samples |
| `FAQ-and-Troubleshooting.md` | Common problems |
| `Development-Notes.md` | Contributor guide for the main repository |

## Editing Guidelines

- Internal links: `[[Page Name]]` or `[[Text|Page-Name]]`. In tables, use `[Text](Page-Name)`, because the `|` in `[[Text|Page-Name]]` breaks the table.
- Links to a heading: `[Text](Page-Name#-anchor)`. GitHub drops the emoji from a heading's anchor but keeps the space as a leading `-` (`## 📖 Overview` → `#-overview`). An emoji with a variation selector (e.g. `⚙️`) leaves an invisible U+FE0F in the anchor, so prefer emojis without one on headings that are linked to.
- Links into the main repository are absolute: `https://github.com/atc-net/atc-kusto/blob/main/...` for files, `.../tree/main/...` for folders.
- File names use kebab-case with `.md` extension.
- Update `_Sidebar.md` when adding a page.
- Use emoji icons on page titles and `##` headings, consistent with existing pages.
- Only document behaviour that the README or the source confirms. Don't put cluster names, tenant ids or other private details in examples; use `https://help.kusto.windows.net` or `mycluster`.
