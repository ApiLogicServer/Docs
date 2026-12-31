# Docs: guidance for AI assistants

Internal working rules for editing this site (mkdocs, Material). Soft rules unless marked otherwise. The site itself is
public: write every page for a user of the product.

## Navigation and table of contents

- **Nav and page TOC entries should not wrap** (soft rule; exceptions will occur). The left nav is narrow: keep a nav
  label to about 25 characters, and a nested one shorter (it is indented). Prefer a short label in `mkdocs.yml` over the
  page's full title; put the detail in the page. Same for headings that appear in a page's TOC (right side).
  Example: "One Project, Your Words, Your IDE" wrapped under Design Goals.

## Never on a public page (hard rule)

- Acquirers, acquisition or due diligence; analyst firms; customers by name; our internal deck, slides or planning
  notes. Internal notes go in `ApiLogicServer-src/internal_dev/`, not here.

## Writing

- Put a blank line before every list, or mkdocs renders it as one run-on paragraph.
- Make pages scannable: short paragraphs, a few key ideas in bold.
- Name things; do not refer to steps or options by number in prose.
- Mermaid renders on this site (```mermaid fences, `mkdocs.yml` custom_fences).
