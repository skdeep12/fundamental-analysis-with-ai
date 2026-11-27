# Pi company research skills — v0.2

Three portable Markdown skills for building, updating and evaluating an evidence-grounded public-equity business model. No database, scripts, API keys, scheduler, or vendor dependency is bundled.

## Install
Clone this branch or extract the archive into a research project so `.pi/skills/` is under the project root. Keep all three skill folders together (they share reference files). Alternatively, copy the three directories in `.pi/skills/` into `~/.pi/agent/skills/` for global use. Start Pi in the research project; review/trust project skills if prompted. Use `/reload` if already running, or restart. Pi docs: https://github.com/badlogic/pi-mono/blob/main/packages/coding-agent/docs/skills.md

## Use
```text
/skill:company-research Research NSE:ANGELONE. Build the baseline business model.
/skill:company-update NSE:ANGELONE. Check new material disclosures since last covered date.
/skill:company-evaluate NSE:ANGELONE. Is it a solid business independent of valuation?
```
Targeted exploration: `/skill:company-research NSE:ANGELONE. Investigate durability of brokerage revenue and regulatory exposure.`
Historical evaluation: `/skill:company-evaluate NSE:ANGELONE as of 2025-03-31 using only publicly available evidence by that date.`
User-supplied PDFs/Markdown or configured public-search tools can be used. Pi skills are instructions, not tools: install/configure appropriate public web/document retrieval separately if needed. If none are available, the agent must report the resulting evidence limitations. No credentials belong in Markdown. No automated updates unless you arrange a scheduler separately.

## Storage architecture (created on first research run)
```text
research/
  companies/nse-angelone/
    sources/
      index.md                # Git-tracked source manifest
      raw/<category>/         # local originals; ignored
      text/<category>/        # local extracted text; ignored
    knowledge/
      company.md
      evidence.md
      events.md
      management.md
      hypotheses.md
    research-state.md
    assessments/YYYY-MM-DD.md
  industries/<sector-slug>/    # optional shared research
    sources/index.md
    sources/raw/
    sources/text/
    knowledge/industry.md
```
Markdown knowledge, source indexes and assessments are suitable for version control and public sharing when they contain only public, publication-safe information. Do not commit original PDFs, news article bodies, transcripts, HTML or extracted text; store permitted copies in the ignored source folders. Each source index records stable IDs, original public links, publication/retrieval dates, versions, relative local paths and checksums when available. A new checkout can attempt to retrieve missing originals and reprocess the model; inaccessible or changed sources must be flagged. Git does not back up ignored artifacts. No automatic pushing of research outputs.

See [storage architecture](.pi/skills/company-research/references/storage-architecture.md) and [memory contract](.pi/skills/company-research/references/memory-contract.md). Existing flat workspaces can migrate without losing their claim history. Pi skills are instructions, not document downloaders.

Reprocess from indexed evidence:
```text
/skill:company-research NSE:ANGELONE. Reprocess indexed sources using the current ontology; reuse local originals and retrieve missing sources where possible.
```

## Quick acceptance checks
- Run research on an issuer with accessible public disclosures: ensure the five knowledge files, research-state.md and sources/index.md exist, key claims cite source IDs and locators, and missing information is marked unknown.
- Supply an announcement: update should append evidence/events, revise affected model drivers, and retain older claims.
- Evaluate: should produce a new dated assessment, cite evidence and give counterarguments without a buy/sell recommendation.
- Try an earlier cutoff: no later-publicized evidence should be used in the conclusion.
- Try without a retrieval tool: no fabricated searches or citations; incomplete coverage is visible.

Version 0.2: storage architecture and source indexing added. Workflow and templates are authored and structurally checked, not validated in a live Pi session or against real issuers. Defaults (three skills, 3–5 years of baseline history, file layout) are pragmatic choices, not investment requirements.
