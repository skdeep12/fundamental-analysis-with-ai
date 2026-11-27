# Enterprise economic ontology

A listed company is a partially observable economic system that deploys resources and capabilities to create offerings, exchanges those offerings for economic returns, and allocates capital to maintain, grow or distribute value. We reconstruct only a minimum sufficient public-evidence model. An ontology is descriptive; quality judgments are a separate layer.

## Root domains (recursive)
| Domain | Questions and typical children |
|---|---|
| Market | Demand, customer alternatives, industry structure, regulation, growth, cycles |
| Value proposition | Products/services, customer segments, needs, willingness to pay, retention, channels |
| Economic engine | Revenue streams, volume, pricing, mix, costs, unit economics, cash conversion |
| Productive capabilities | People, processes (where material), machines/assets, technology/IP, distribution, capacity, partners |
| Competitive advantage | Sources of differentiation, evidence of persistence, barriers, replication risk |
| Capital and growth | Funding, assets, liabilities, capital employed, reinvestment, incremental returns, distributions, dilution |
| Resilience | Liquidity, leverage, concentration, dependencies, cyclicality, disruption and stress |
| Governance | Legal identity, ownership, control, leadership, incentives, related parties, commitments, actions |

Use a root-level summary first, then expand material segments or nodes into sector-specific drivers. Keep cross-node dependencies explicit; hierarchy is for navigation, not causality. Legal entities, segments, geography and product definitions may overlap; avoid double counting.

## Primitives
- Entity: identified company, subsidiary, segment, person, customer group, supplier, asset, product or external party. Actor and resource are roles, not mutually exclusive kinds.
- Stock: accumulated quantity at a date (cash, inventory, loans, productive capacity, obligations). Reconcile opening + inflows - outflows + other adjustments = closing where feasible; do not treat revenue as a stock.
- Flow: movement or change over a period (sales, funding, costs, production, capex, repayment, customer acquisition/churn). Cash flows differ from accrual revenue and expenses.
- Capability: demonstrated or claimed ability to produce an outcome using resources. Capacity is potential, output is realized activity. Do not invent private process detail.
- Event: dated action or occurrence affecting state, relationships or constraints; separate announcement, approval, execution and outcome.
- Claim: attributable assertion or derived proposition about any node, edge or event; retain evidence and epistemic status.
- Economic driver: variable or mechanism material to future economics (quantity, price, cost, capital, risk, duration). Describe direction, magnitude/range if supported, time lag, dependencies and sensitivity.

## Relationships
Examples: owns, controls, funds, owes, supplies, serves, competes-with, depends-on, enables, constrains, produces, monetizes, changes, allocates-to. Distinguish structural links, accounting identities, empirically observed association and hypothesized causality. Give material edges evidence IDs and scope/time. Feedback loops may exist.

## Knowledge representation
Source → document → evidence excerpt/table → claim → model node/edge → evaluation/hypothesis. Record evidence provenance, publication date, effective date or measurement period, ingestion date and scope. Label claim form (measurement/event/intent/commitment/opinion/explanation/forecast) separately from epistemic status (reported/derived/inferred/hypothesized/unknown). Record corroboration, dispute, and supersession independently. A management statement is proof of a statement, not necessarily its content. Confidence is reasoned, not an arbitrary model probability.

## Expansion rule
Expand a node only if it may change expected cash generation, competitive durability, reinvestment potential, resilience, or stewardship. Stop at an economically useful abstraction or an explicit public-evidence limit. E.g. brokerage onboarding matters through conversion, CAC or compliance; its internal microservices do not matter unless a material issue requires investigation.
