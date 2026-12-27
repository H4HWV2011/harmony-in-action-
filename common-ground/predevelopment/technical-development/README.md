# <img src="../../../media-assets/header-accent-technical.svg" alt="" width="9" height="34"> H4H–KTS relationship and technical predevelopment evidence

<img src="../../../media-assets/cue-institution.svg" alt="" width="20" height="20"> **Institutional identity** · <img src="../../../media-assets/cue-technology.svg" alt="" width="20" height="20"> **Technology and governance**

This page links the project’s technical service records, founder contribution record and local ALLIS release evidence.

Kidd's Technical Services originated through collaboration with Harmony for Hope, Inc. on MountainShares. ALLIS subsequently emerged as a distinct computational intelligence and governance product owned and developed by KTS. The current [KTS corporate repository](https://github.com/kiddstechnical/Kidds-Technical-Services) describes an independent commercial LLC owned and directed by Carrie Kidd.

## Project services

| Work covered | What the public records establish |
| --- | --- |
| MountainShares foundations | SOW-000 covers planning and building servers, databases, map layers, data pipelines and application interfaces. It also covers backups, recovery plans and operating instructions for handoff. [Foundational scope](https://github.com/H4HWV2011/New-River-Gorge-Safety-Heritage-Mesh-Pilot/blob/676d1af83c65f05494155a4149df0775bacc0927/02_organization/governance/related_party_services/Statement_of_Work_SOW-000.md) |
| Early operations and program support | SOW-001 covers maintaining approved software and geospatial services, troubleshooting, preparing demonstrations and documenting work for H4H and its partners. Work at 704 Main Street requires site-specific approval. A public mesh installation would also need funding, permissions and commissioning. [Operational scope](https://github.com/H4HWV2011/New-River-Gorge-Safety-Heritage-Mesh-Pilot/blob/676d1af83c65f05494155a4149df0775bacc0927/02_organization/governance/related_party_services/Statement_of_Work_SOW-001.md) |
| ALLIS development | KTS maintains a local release of ALLIS. Public use in Mount Hope remains proposed. [Release record](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/62485ce918f66a07f4c7d6176618016f45f90ce6/acceptance/closeout/r0222-production-activation.md) |

The Mesh Pilot portfolio identifies its master agreement and two statements of work as public reference copies of executed instruments with Carrie Ann Kidd d/b/a KTS. The parties retain the controlling signed originals. A statement of work defines authorized scope. Delivery, acceptance, payment and any later assignment to the LLC require their own records. [Agreement history](../../organizations/harmony-for-hope/agreements/README.md)

## How Ms. ALLIS fits into MountainShares Commons

**ALLIS** is the system Kidd’s Technical Services owns and develops. **Ms. ALLIS** is the community assistant that MountainShares plans to introduce through **MountainShares Commons**, its public-facing application. Harmony for Hope provides the charitable setting for that introduction. The local ALLIS release gives the project a technical starting point. Public access to the assistant and any later financial functions have separate release requirements. [MountainShares public guide](mountainshares/01-public-guide.md)

For example, a visitor might ask Ms. ALLIS which historic site is nearby and when it is open. The planned geography and time components would help her identify the right place and check when the published hours apply. Public sources could answer that question. Using a resident’s private memory would require separate permission. The architecture records below show which parts of that design KTS has tested.

## ALLIS architecture and development status

Kidd’s Technical Services develops ALLIS locally. The December 2026 release (R0222) lets a signed-in person ask a question and receive an answer. Its release record, earlier engineering records and development plan cover different stages of the work. Public use in Mount Hope remains proposed. [R0222 release scope](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/62485ce918f66a07f4c7d6176618016f45f90ce6/CURRENT.md)

| Component | What the records show |
| --- | --- |
| Blood-Brain Barrier | The August 2026 build tested a safeguard between tentative machine reasoning and actions with lasting effects. Routine filtering and permission to act on personal data have separate checks. [As-built safeguard record](https://github.com/H4HWV2011/msjarvis-public-docs/blob/64587cb5ae6944dd2d11e2eaaedead3831095336/thesis/16-blood-brain-barrier-and-safeguards.md) |
| Private memory (`H_people`) | R0222 tested reading one private record with permission that expired after use. Separately, KTS proved properties of a mathematical model that gives each person an isolated memory space. The running release stores records with permissions. Integration of the modeled geometry remains open. [Runtime boundary](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/62485ce918f66a07f4c7d6176618016f45f90ce6/architecture/private-state/h-people-boundary.md) · [Model and proof](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/e9c9383bf073d9f302ff474a2917cd1b4b7374e79015b98db4b5402bcf8f1c72/source/r0222-h-people/README.md) |
| Consciousness coordinator and protocol | The earlier build connected the gateway, reasoning sandbox and bridge. Its published procedure checks whether those services can see one another and route work. “Consciousness coordinator” is the project's name for this software architecture. KTS also published a research protocol for testing how ALLIS identifies a place across changes in wording, geography and time. [Built components and checks](https://github.com/H4HWV2011/msjarvis-public-docs/blob/64587cb5ae6944dd2d11e2eaaedead3831095336/thesis/25-consciousness-coordinator-and-services.md) · [Research protocol](https://github.com/H4HWV2011/msjarvis-public-docs/blob/64587cb5ae6944dd2d11e2eaaedead3831095336/docs/vision/The%20Governed%20Sovereign%20Intelligence.md) |

### Hilbert domains planned for integration

ALLIS uses *Hilbert domain* to describe a mathematical representation of a particular kind of information. Each domain needs its own evidence before it can supply information to a live answer. Full smart-contract Hilbert state remains a development goal. [State model](https://github.com/H4HWV2011/msjarvis-public-docs/blob/64587cb5ae6944dd2d11e2eaaedead3831095336/thesis/04-hilbert-space-state.md) · [Qualification plan](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/62485ce918f66a07f4c7d6176618016f45f90ce6/architecture/state-models/hilbert-qualification-plan.md)

| Domain | Starting point for the planned work |
| --- | --- |
| Geography and application state (`H_geo`, `H_App`) | KTS qualified a static geographic representation and modeled its relationship to application state. Connecting those representations to live conversation requires a later release. [Domain interfaces](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/62485ce918f66a07f4c7d6176618016f45f90ce6/architecture/state-models/hilbert-projection-interfaces.md) |
| Public persons | The roadmap includes public information about people in civic roles. The existing `H_p` civic projection runs separately from chat. Private personal records have their own rules under `H_people`. [Current domain status](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/62485ce918f66a07f4c7d6176618016f45f90ce6/CURRENT.md) |
| Time and community | The time work distinguishes when something happened or applied from when it was recorded. The release plan keeps `H_t` and `H_time` distinct pending review. The community model (`H_commons`) describes how to combine anonymized contributions. Live conversational use of these domains remains planned. [Time qualification](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/62485ce918f66a07f4c7d6176618016f45f90ce6/architecture/state-models/hilbert-qualification-plan.md) · [Community model](https://github.com/H4HWV2011/msjarvis-public-docs/blob/64587cb5ae6944dd2d11e2eaaedead3831095336/thesis/51-The%20Community%20Hilbert%20Commons%20%E2%80%94%20Anonymized%20Aggregation%20Over%20Sovereign%20Subspaces.md) |
| Spiritual domain | The earlier architecture documents values-guided routing, including when to refer a matter to a person. A distinct spiritual Hilbert domain remains proposed. [Spiritual Root and Mother Carrie protocols](https://github.com/H4HWV2011/msjarvis-public-docs/blob/64587cb5ae6944dd2d11e2eaaedead3831095336/thesis/34-spiritual-root-and-mother-carrie.md) |

## Institutional relationships

| Organization / development | Distinct role |
| --- | --- |
| [Harmony for Hope, Inc.](../../organizations/harmony-for-hope/README.md) | Nonprofit maintaining Harmony in Action and incubating Common Ground's community work |
| [Kidd's Technical Services, LLC](../../organizations/kidds-technical-services/README.md) | Independent commercial technical-services business; owns ALLIS and retains its commercial accounts, operations and intellectual property |
| MountainShares | Intended separate member-governed DUNA |
| MountainShares Commons | Public-facing application of MountainShares |
| [Fayette & Mercer Community Land Trust](../../initiatives/community-land-trust/README.md) | Proposed locally governed property stewardship institution intended to become independent |
| ALLIS | Distinct KTS-owned computational intelligence and governance product |

H4H and KTS share an overlapping founder/leadership relationship, not common ownership. H4H is not a KTS owner or subsidiary; KTS is not an H4H program or automatic vendor. Each maintains separate assets, finances, rights and decision-making. Written agreements and independent approvals establish specific transactions. Any DUNA-side or land-trust governance remains with the respective institution.

## Current KTS corporate source records

| Document | Relevance |
| --- | --- |
| [Related-Party Boundaries](https://github.com/kiddstechnical/Kidds-Technical-Services/blob/10a14e35a8860684aba89ea03cd00ad37edac153/01_Company/Related-Party%20Boundaries.md) | Operational, financial, conflict-of-interest and intellectual-property separation |
| [Agreement Framework](https://github.com/kiddstechnical/Kidds-Technical-Services/blob/10a14e35a8860684aba89ea03cd00ad37edac153/06_agreements/Agreement_Framework.md) | Written contractual arrangements for defined services and deliverables |
| [FTIS-001 — Founder's Technical Investment Statement](https://github.com/kiddstechnical/Kidds-Technical-Services/blob/10a14e35a8860684aba89ea03cd00ad37edac153/evidence/FTIS-001_Founders_Technical_Investment_Statement.md) | KTS-controlled evidence record, version 1.0, effective August 20, 2026 |
| [FTIS-001 — Source and Valuation Notice](https://github.com/kiddstechnical/Kidds-Technical-Services/blob/10a14e35a8860684aba89ea03cd00ad37edac153/evidence/FTIS-001_Source_and_Valuation_Notice.md) | Purpose-specific valuation and use limitations |

### Documented founder contribution

The current KTS FTIS-001 records **6,067.5 hours** of founder technical investment over March 23, 2025–May 14, 2026, with **$0 cash compensation** for that contribution. This is KTS's founder-contributed non-cash labor record; it does not establish an amount owed by H4H, cash investment, an independently audited valuation, an eligible grant match or a payment authorization. The source notice distinguishes purpose-specific valuations from a general company valuation. No dollar value is assigned here.

## Historical development instruments

The earlier H4H/MountainShares documents describe the trade-name contractor posture prior to LLC formation.

- [Historical H4H agreement index](../../organizations/harmony-for-hope/agreements/README.md) — MSA, SOWs, fee amendment, scope request, status memorandum and older FTIS.
- [Historical H4H COI-001](https://github.com/H4HWV2011/msjarvis-public-docs/blob/2e6127327a753d41e38587084d9d5aee8dd8c9fc/docs/contract/H4H/Conflict-of-Interest%20and%20Recusal%20Policy.md) — June 19, 2026 draft with proposed DUNA mirror provisions.
- [Historical Founder Capital Instrument Agreement](https://github.com/H4HWV2011/msjarvis-public-docs/blob/2e6127327a753d41e38587084d9d5aee8dd8c9fc/docs/contract/H4H/Founder%20Capital%20Instrument%20Agreement.md) — draft KTS-side instrument.

The historical founder-capital draft refers to COI adoption, while the COI source itself is marked draft. This index does not resolve that discrepancy by asserting adoption or execution; actual board and executed records determine such status. Likewise, no assignment of the earlier trade-name instruments to the LLC is inferred.

The current KTS FTIS and historical H4H-side FTIS are separately versioned records with different document owners and purposes; they are not interchangeable or additive.

## Governance and scope

- [H4H governance](../../organizations/harmony-for-hope/governance/README.md)
- [KTS governance](../../organizations/kidds-technical-services/governance/README.md)

Predevelopment evidence records institutional history. It does not confer access to protected people-space, authority to deploy ALLIS, ownership of other institutions, or entitlement to their assets.

Source links are pinned to the reviewed commits; original repositories and document ownership are preserved.

[Predevelopment index](../README.md) · [Common Ground](../../README.md)

## Related participation planning

[Technical participation and testing](participation-planning.md) indexes the historical Community Champion and Safety Champion participation instruments and the separate proposed paid specialist testing cohort.

## MountainShares public information

[MountainShares public information index](mountainshares/README.md) includes the principal [Economic Outlook and Institutional Review](mountainshares/MountainShares_Commons_Economic_Outlook_and_Institutional_Review_Complete.pdf) and companion publications for community, banking, funding, commercial and research readers. These materials distinguish the planned introduction of Ms. ALLIS from separate economic and financial activation, and preserve the classification and limitations of the two founder-contribution records.
