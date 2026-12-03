# Deployment summary

This environment demonstrates how synthetic community-health data moves from
Azure SQL into Microsoft Fabric for reporting and natural-language questions.

For the walkthrough, use the [step-by-step demo guide](presenter-runbook.md).

## Environment

| Component | Configuration |
|---|---|
| Azure resource group | `rg-e2e-sql-to-fabricagent` |
| Azure SQL server | `sql-e2e-fabricagent-dev-3af2`; private access and Microsoft Entra authentication |
| Azure SQL database | `sqldb-community-health`; Standard S3, 100 DTU |
| Virtual network | `vnet-e2e-fabricagent` |
| Key Vault | `kv-e2e-fabric-3af2` |
| Main Fabric capacity | `fabriccapacitydemo001b`, West US 3 |
| Main workspace | `ws-e2e-sql-to-fabricagent` |
| Mirrored database | `CommunityHealthOLTP_Mirror` |
| Source initialization pipeline | `pl_initialize_azure_sql_source` |
| Analytics pipeline | `pl_load_community_health_analytics` |
| Warehouse | `CommunityHealthAnalyticsWH` |
| Semantic model | `Community Health Access Model` |
| Published Data Agent | `SFDPH Community Health Analyst` |
| Published optional comparison baseline | `SFDPH Community Health Analyst - Warehouse Baseline`; main workspace |
| Published optional ontology agent | `SFDPH Community Health Analyst - Ontology`; main workspace |
| Companion Fabric capacity | `fabriccapacitydemo001`, West US |
| Companion workspace | `ws-e2e-sql-to-fabricagent-iq` |
| Optional ontology | `CCSF_Community_Health_Demo_Ontology` |
| Optional OneLake projection | `CommunityHealthOntologyLH`; five shortcuts to Warehouse reporting tables |

## Data flow

1. **Azure SQL** stores synthetic clients, appointments, referrals, programs,
   facilities, and capacity records.
2. **Fabric mirroring** replicates the operational records into OneLake through
   the private source connection and Fabric VNet gateway.
3. **The analytics pipeline** prepares Warehouse reporting tables using a full
   refresh. It groups appointment and referral records and excludes small groups.
4. **The Direct Lake semantic model** defines shared measures over the reporting data.
5. **The published Data Agent** uses the semantic model to answer questions.

The local FastAPI application is a separate, in-memory sample. It does not write
to Azure SQL or supply data to this deployed path.

## Medallion mapping

Medallion architecture separates source-aligned data, prepared data, and
business-ready data. This deployment maps those responsibilities to the existing
SQL-first flow:

| Role | Location | Processing |
|---|---|---|
| Source | Azure SQL `health` tables | Synthetic operational records |
| Bronze-like | `CommunityHealthOLTP_Mirror` | Replicate source state into OneLake |
| Silver-like | Warehouse `analytics` schema | Load typed facts and dimensions; convert appointment timestamps to dates |
| Gold | Warehouse `reporting` schema | Group appointments/referrals, exclude groups below 11 records, and prepare facility/program and capacity reporting |
| Consumption | Direct Lake semantic model and published Data Agent | Calculate shared measures and answer questions over gold data |

The [refresh SQL](../fabric/warehouse/003_refresh_analytics.sql) loads the
`analytics` tables first, then materializes `reporting` tables in the same
transaction. The [reporting views](../fabric/warehouse/002_privacy_views.sql)
define the appointment/referral grouping and small-group filtering.

This is **medallion alignment, not a separately deployed three-layer lakehouse
architecture**. Both Warehouse schemas share one full-refresh pipeline. The
mirror represents source state rather than an immutable history of every change.
Silver-like preparation is limited; comprehensive cleansing, deduplication, and
rejected-record quarantine are outside the sample.

All three data responsibilities are in the main workspace. The companion
workspace supplies optional ontology context over gold data, not a separate
bronze, silver, or gold layer. Schema separation alone does not establish access
isolation; permissions require separate testing.

For the broader pattern, see
[Microsoft's Fabric medallion guidance](https://learn.microsoft.com/en-us/fabric/onelake/onelake-medallion-lakehouse-architecture).

## Reporting tables

The Warehouse's `reporting` schema contains five tables:

| Table | Purpose |
|---|---|
| `Facilities` | Facility names, neighborhoods, and planned capacity |
| `Programs` | Service programs and their facilities |
| `CommunityHealthAccess` | Appointment summaries, completion, no-shows, and wait times |
| `ReferralPerformance` | Referral summaries and completion |
| `FacilityCapacity` | Available and booked capacity by facility and date |

The semantic model uses the three summary tables. The ontology maps its business
concepts to all five reporting tables.

Average wait is total wait days divided by reported appointments. Referral
completion and no-show rates use their respective reported record counts.

## Standard sample values

The sample uses a fixed reference date of **October 1, 2026**. These values apply
to the standard dataset; adding records changes the results.

| Measure | Value |
|---|---:|
| Synthetic clients | 5,000 |
| Source appointments | 90,000 |
| Reported appointments | 70,944 |
| Reported referrals | 12,000 |
| Referral completion | 50% |
| Appointment-weighted average wait | 18.97 days |
| No-show rate | Approximately 19.8% |
| Facility capacity snapshots | 540 |
| September 2026 snapshots above 85% utilization | 11 |
| Distinct facilities contributing those September snapshots | 3 |

Appointment and referral reporting groups smaller than 11 records are excluded.
Reported appointments therefore differ from the source total. These are record
counts, not distinct people or population-adjusted rates.

All records and service patterns are synthetic, not findings about actual services.

## Optional ontology

The companion workspace contains an ontology with five entity types:
**Facility, Program, AccessSummary, ReferralSummary, and CapacitySnapshot**.
Four relationships connect programs to facilities, access and referral summaries
to programs, and capacity snapshots to facilities.

Two published agents in the main workspace support a controlled comparison:

- **SFDPH Community Health Analyst - Warehouse Baseline** uses all five reporting
  tables without ontology context.
- **SFDPH Community Health Analyst - Ontology** uses the same tables, instructions,
  and preview runtime, plus the five-entity ontology context.

The published comparison demonstrated a terminology benefit: the ontology
explicitly defines **Service Line** as a synonym for **Program**, linking
**AccessSummary -> Program -> Facility**. The baseline appropriately said that
the supplied tables did not define that term. Both agents correctly returned
**11 snapshots across 3 facilities** for the September capacity question. Draft
checks also agreed on **18.97 days** weighted wait, **19.84%** no-shows, and
**50%** referral completion.

This demonstrates added domain grounding and answerability, not a general
accuracy improvement or a guarantee. The original semantic-model agent remains
the core demo; it is not the controlled baseline because its source and query
path differ. Use the [comparison steps](presenter-runbook.md#6-optional-explore-and-use-the-business-ontology)
for the exact prompt and expected behavior.

The ontology's item-addressed OneLake binding points directly to the same
Warehouse and its five reporting tables; the agents execute queries against the
mounted Warehouse source. The optional Lakehouse shortcuts are not the active
ontology source. Context injection and successful Warehouse queries do not
establish materialized graph execution; live graph traversal is not validated
in this demo.

For separate ontology deployment, [Deploy-Ontology.ps1](../scripts/Deploy-Ontology.ps1)
uses the local deployment state for the source SQL endpoint, Warehouse workspace
ID, and Warehouse item ID. Explicit overrides are `-WarehouseSqlEndpoint`,
`-WarehouseWorkspaceId`, and `-WarehouseId`. The source IDs identify the Warehouse
in the main workspace, not the companion workspace that contains the ontology.
Existing ontology definitions are preserved unless `-UpdateExisting` is supplied.
The deployment scripts render the ontology definition; they do not configure or
publish these optional comparison agents.

## Access and privacy

- The Azure SQL source uses private connectivity and Microsoft Entra authentication.
- Credentials and local reference material are not included in source control.
- The agent uses aggregate reporting tables rather than client-level source records.
- Small-group filtering is an illustrative reporting control, not a complete
  production privacy solution.
- Restricted-user SQL, OneLake, model, and published-agent permission testing is
  separate from this demo and has not been completed.

## Running and checking the demo

- Follow the [demo guide](presenter-runbook.md) for preparation and the Fabric walkthrough.
- Use [Test-Deployment.ps1](../scripts/Test-Deployment.ps1) to check the data path,
  pipeline completion, reporting tables, and data-quality rules.
- Use the [question bank](../fabric/data-agent/evaluation_questions.json) to compare
  agent answers with SQL and DAX.
- Use [Invoke-FabricDataAgent.ps1](../scripts/Invoke-FabricDataAgent.ps1) for a
  command-line check of the published agent.

No Power BI report is included; the walkthrough uses Warehouse queries, model
exploration, and the published agent.

## Cost management

The main capacity must be Active for the reporting and agent demonstration.
The optional ontology also needs the companion capacity.

Pause demo capacities when they are no longer needed, using
[Set-FabricCapacityState.ps1](../scripts/Set-FabricCapacityState.ps1).
Pausing Fabric does not stop Azure SQL or all storage charges.
