# Azure SQL to Microsoft Fabric Data Agent

An end-to-end demonstration of turning operational data in Azure SQL into
analytics and natural-language answers in Microsoft Fabric.

The scenario uses **synthetic community-health data**: appointments, referrals,
programs, facilities, and service capacity. No real patient or customer records
are used.

**Start here:** [Step-by-step demo guide](docs/presenter-runbook.md).

## What the demo shows

- Replicate Azure SQL data into Fabric using mirroring.
- Prepare aggregate reporting tables in a Fabric Warehouse.
- Define shared business measures in a Direct Lake semantic model.
- Ask a Fabric Data Agent questions about service access and capacity.
- Compare matched agents with and without optional ontology context for business
  terminology and relationships.

Example questions:

- How many reported appointments are in the dataset?
- Which service category has the longest average wait?
- What percentage of referrals were completed?
- How many facility capacity snapshots exceeded 85% utilization in September 2026?

## How the data moves

1. **Azure SQL** holds the synthetic operational records.
2. **Fabric mirroring** replicates those records into OneLake.
3. **A data pipeline and Warehouse** prepare reporting tables and exclude small
   appointment and referral groups.
4. **A semantic model** defines measures such as average wait, no-show rate, and
   referral completion.
5. **A Data Agent** uses that model to answer questions in natural language.

The optional ontology describes facilities, programs, access summaries, referral
summaries, and capacity snapshots. A published ontology-connected agent and a
matched Warehouse-only baseline demonstrate how curated definitions can improve
domain-term answerability. Both use the same reporting tables, instructions, and
preview runtime. Numerical control questions returned the same correct results;
ontology context does not guarantee better answers to every question. Follow the
[optional comparison](docs/presenter-runbook.md#6-optional-explore-and-use-the-business-ontology).
Live graph traversal is not a validated part of this demo.

## Medallion architecture alignment

The demo illustrates **bronze, silver, and gold responsibilities** in a compact,
SQL-first flow:

| Role | Demo component | Purpose |
|---|---|---|
| Source | Azure SQL | Operational records |
| Bronze-like | Mirrored database in OneLake | Source-aligned replicated data |
| Silver-like | Warehouse `analytics` tables | Typed facts and dimensions for analytical preparation |
| Gold | Warehouse `reporting` tables | Business-ready summaries, small-group filtering, and capacity data |
| Consumption | Semantic model and Data Agent | Shared measures and natural-language answers |

These are logical responsibilities, not three separately deployed medallion
lakehouses. Silver-like preparation and gold reporting share one Warehouse and
one full-refresh pipeline. The mirror is not an immutable change archive, and
the demo does not include comprehensive cleansing or deduplication.

The optional ontology describes business context over the reporting data; it is
not another medallion layer. The main and companion workspaces are not layer
boundaries.

See the [deployment mapping](docs/deployment-summary.md#medallion-mapping) and
[walkthrough talking points](docs/presenter-runbook.md#explain-the-medallion-flow).

## Sample dataset

| Record type | Count |
|---|---:|
| Synthetic clients | 5,000 |
| Source appointments | 90,000 |
| Referrals | 12,000 |
| Facility capacity snapshots | 540 |

The standard reporting dataset contains **70,944 appointments** after excluding
groups smaller than 11 records. It uses a fixed reference date of October 1, 2026.
These are sample values, not findings about actual services or residents.

## Repository contents

| Folder | Contents |
|---|---|
| [database](database) | Source schema, synthetic data, validation queries, and access-control examples |
| [fabric](fabric) | Warehouse, pipeline, semantic-model, ontology, and Data Agent definitions |
| [scripts](scripts) | Deployment, validation, agent-query, and capacity-management tools |
| [infra](infra) | Azure infrastructure definitions |
| [src](src) | Optional local FastAPI application for exploring synthetic data |
| [tests](tests) | Automated data, API, model-definition, and tooling checks |
| [docs](docs) | Demo guide and deployment information |

## Run the demo

Follow the [demo guide](docs/presenter-runbook.md) in an already-configured
environment with the required Fabric workspace access and active capacities.
The deployment scripts contain settings for the sample environment; review those
settings before using them in another environment.

### Optional local API

The local API generates an in-memory dataset. It does not populate Azure SQL or
feed the Fabric demonstration.

With Python 3.12:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
uvicorn main:app --host 127.0.0.1 --port 8000
```

Open `http://127.0.0.1:8000/docs` to explore the API.

## Privacy and scope

- All records and patterns are synthetic; this is not a clinical application.
- Reporting totals count records, not distinct people or population-adjusted rates.
- Small-group filtering illustrates a reporting control, not a complete production
  privacy solution. Production use requires separate security and governance review.
- Pause Fabric capacities after use. Azure SQL and some storage charges continue
  while Fabric is paused.
