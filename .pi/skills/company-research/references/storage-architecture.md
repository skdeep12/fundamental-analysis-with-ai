# Storage architecture — Markdown + local source archive

## Purpose
Build a portable, version-controlled research workspace from public evidence. Source files remain local; an index of sources is committed so a fresh checkout can retrieve and reprocess them. The model is a derived, revisable interpretation, not the original evidence. This is a convention, not a bundled downloader, parser, or backup service.

## Default layout
```text
research/
  companies/
    <exchange>-<ticker>/
      sources/
        index.md                     # tracked
        raw/                         # ignored
          annual-reports/
          quarterly-results/
          exchange-announcements/
          earnings-calls/
          investor-presentations/
          management-interviews/
          news/
          other/
        text/                        # ignored; extracted text/Markdown
          <category>/
      knowledge/
        company.md
        evidence.md
        events.md
        management.md
        hypotheses.md
      research-state.md
      assessments/
        YYYY-MM-DD.md
  industries/
    <sector-slug>/
      sources/
        index.md
        raw/
        text/
      knowledge/
        industry.md
```
Industry workspaces are optional and shared across companies; use relative links or fully scoped source IDs when citing cross-workspace evidence. No industry directory is required for a company research run. Keep installed skill definitions separate from research memory. Honor a user-specified workspace with equivalent protection; the repository ignore rules cover only the default research/ tree. Check ignore coverage for any custom workspace before staging.

## Git/publication contract
- Track skills, templates, source indexes, derived knowledge (including evidence/claims, hypotheses and dated assessments) and research state. The workspace may be public; only publish information suitable for public sharing, based on public evidence. Do not include credentials, private URLs or personal/confidential information.
- Do not commit original PDFs, HTML captures, downloaded documents, full news article text, transcripts or extracted text (including Markdown). They are reproducible local artifacts under sources/raw/ and sources/text/. Keep all source payloads inside these ignored folders regardless of extension.
- The only tracked file under each sources/ directory is index.md. It stores metadata, links and local relative paths, not document bodies. Verify with git check-ignore before staging source artifacts; do not force-add them. Never automatically commit or push research output unless requested.
- Keep public knowledge files to original analysis, faithful factual data, and minimal permitted excerpts with attribution; no full article text or long copied passages. Respect access and retention rights. If copying is not permitted, retain metadata and references only.
- Git does not back up ignored files; preserve any necessary and permitted local archive separately. An index is a retrieval recipe, not a guarantee that a URL remains accessible or unchanged.

## Source index contract
Allocate stable source document IDs SRC-0001, SRC-0002, etc. within each company or industry workspace; never reuse. Each material source actually consulted gets an entry in sources/index.md, even when only an online view was possible. Record original publisher/issuer, title, source category, original public URL (and alternate official URL if known), published date, applicable period, retrieval date, locator/identifiers (e.g., exchange announcement ID), relative raw and extracted paths if present, MIME type if known, SHA-256 of exact raw bytes when available, revision lineage and availability status. Use source-index template. Unknown fields remain unknown. Never invent hashes, dates or local files.

Deduplicate the same document/version by authoritative ID, URL and/or verified hash; multiple URLs may refer to one source. Changed bytes or amended documents receive new IDs linked to earlier versions. Do not overwrite immutable local originals. Prefer filenames with the source ID (e.g. SRC-0001-annual-report.pdf) and record actual paths relative to the workspace, not absolute machine paths. Evidence records reference SRC-IDs plus precise page/section/table/timestamp; source URLs remain visible where needed.

## Ingestion and reprocessing
1. Inspect source index before fetching. Reuse a verified local original if available; check hash if recorded. Otherwise try the indexed original URL/identifier and approved alternatives using available tools, without bypassing access restrictions.
2. Save permitted original bytes in sources/raw/<category>/ and optionally extract text to sources/text/<category>/. Record actual status, path, hash and extraction format/tool/version when known. If tools cannot save originals, retain index metadata and mark remote-only or unavailable. Never imply caching succeeded if it did not.
3. If a downloaded document differs from its recorded checksum, retain as a distinct version; do not silently treat it as the historical source. Respect historical disclosure cutoff and flag inaccessible or unverifiable versions.
4. Extract material claims and connect evidence to source IDs. Update the derived knowledge and research state using the memory contract.
5. For an explicit reprocessing request, reconstruct the selected knowledge from indexed sources with the current ontology, preserving source IDs, prior claims/revisions, and dated assessments. Reuse local files first; retrieve missing originals as above; note coverage gaps and distinguish verified originals from replacements. A fresh checkout may lack local artifacts and not all sources will be recoverable. No fabricated retrieval or evidence.

## Legacy layout
For existing V0.1 workspaces with five knowledge files at issuer root, detect them before initialization. If no conflicting destination exists, move those files into knowledge/ and adjust relative links; preserve IDs and content, leave research-state.md and assessments/ at root. If both layouts exist, reconcile without overwriting either; record unresolved conflicts. Backfill source index from existing evidence URLs and locators, mark unverified/missing originals honestly. Never download an entire corpus automatically just to migrate.
