---
name: company-update
description: Incrementally update an existing public-company Markdown research model using new exchange announcements, financial results, news, leadership statements, or other public evidence; reconcile changes and track investment hypotheses.
---
# Company update

Read `../company-research/references/memory-contract.md`, `../company-research/references/ontology.md`, `../company-research/references/storage-architecture.md`, and `../company-research/references/research-method.md` relative to this skill directory. Use the shared quality framework to judge materiality.

1. Resolve issuer, research directory and requested cutoff. Load existing `knowledge/company.md`, `research-state.md`, `knowledge/hypotheses.md`, `sources/index.md` and relevant log entries. Detect legacy layout per storage architecture. If no model exists, follow `../company-research/SKILL.md` to initialize a baseline. Do not silently assume a baseline.
2. Establish the last successfully covered date per source/channel, not merely the last run date. Inspect user-supplied evidence or search the uncovered interval through the cutoff. Include overlap for delayed publication, corrections and missed filings. Check exchange/company announcements, results, management statements, independent news and other material channels, where accessible. Record actual coverage and blockers; never claim exhaustive monitoring.
3. Verify original documents, de-duplicate syndicated coverage and identify amendments/restatements. Record distinct publication and effective dates; distinguish intention, approval, completion, and outcome. Index new sources and versions; record actual local availability, reuse cached documents and retain permitted originals/text only in ignored source folders. Capture SRC-, evidence and claim IDs before updating conclusions.
4. For each material change, identify affected model nodes/drivers and hypotheses. Ask what changed, why it matters, expected mechanism, alternative explanations, and what evidence would confirm or refute it. Classify implications as positive, negative, mixed, or unclear for business quality; justify direction, avoid unsupported forecasts.
5. Append new events, management observations, evidence, and relevant hypothesis revisions. Update current model and coverage records without erasing previous claims. Mark obsolete assertions superseded; preserve contradictions. Update research priorities and note any quality assessment made stale by the change.
6. Return a concise delta: new material facts, changed drivers, confirmed/weakened hypotheses, new risks and unknowns, coverage gaps and modified paths. If nothing material was found, distinguish verified absence in checked sources from unknown coverage.

Do not automatically run again later. This skill is an on-demand procedure; recurring observation requires separately configured scheduling and tools. Never overwrite an existing assessment without preserving history.
