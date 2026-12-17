# DIP API documentation

OpenAPI 3.0 specifications for the Elexon **Data Integration Platform (DIP)**: the APIs that market participants
use to send messages and reports through the DIP and to receive publications from it.

**To read the documentation, go to https://dip-api-documentation.elexon.co.uk.** It shows the two most recent
API versions, fully resolved and rendered. This repository holds the source those pages are built from.

## Background

The DIP and these specifications were designed by the **Market-wide Half-Hourly Settlement (MHHS) Programme**, as
part of the MHHS design alongside the Interface Catalogue (DES138) and the End-to-End Solution Architecture (E2E001).

| When | What happened |
|---|---|
| Late 2022 | First drafts of the specifications (0.x), published on SwaggerHub under the MHHS Programme. |
| 31 October 2022 | The MHHS Design Advisory Group (DAG) approves the Physical Design Baseline (**Milestone M5**), subject to a work-off plan. |
| 16-17 February 2023 | DAG approves the re-baselined design and **version 1.0** of the specifications is published to match. |
| 2023 to September 2024 | The design is maintained through MHHS Interim Releases (IR1 to IR8.3), giving versions 1.1 to **1.8.3**. Each change was raised as a Design Issue Notification (DIN); see [docs/din-history.md](docs/din-history.md). |
| July-September 2025 | Ahead of go-live, the MHHS Programme hands the DIP over to **Elexon as DIP Manager**: the platform and these specifications are formally accepted on 31 July 2025, and the wider design artefacts, including the DIN Log, follow on 1 September. |
| September 2025 | Version **2.0.1**, the first release for go-live, is published by the DIP Manager. On 22 September, **Milestone M10**, central systems cut over to the MHHS arrangements. |
| 2026 | The specifications move from SwaggerHub to this repository, with the documentation site above. |

Since go-live, changes follow the DIP Manager's change process: they are agreed at DCAB and tracked by Elexon
change references rather than DINs.

## What the API covers

The main specification, *DIP - Send Messages & Receive Publications*, defines:

- sending messages and reports, and the webhook for receiving them
- sending status messages, and the webhook for receiving them
- replaying and requeuing messages and status messages
- message delivery status
- message validation endpoints

A separate specification, *DIP - Send M16 Data to ECS*, covers the ISD publication.

## What's in this repository

The specifications are split across several files that reference each other with relative `$ref`s.
Each file is "unresolved", meaning it still points to the others rather than containing everything itself.

| File | Contents |
|---|---|
| [SubmitEvents-unresolved.yaml](SubmitEvents-unresolved.yaml) | **The main API**: endpoints, request and response bodies, webhooks. This is the root that everything else hangs off. |
| [Interfaces-EventCodes-unresolved.yaml](Interfaces-EventCodes-unresolved.yaml) | Message payloads for each interface (IF-nnn) and report (REP-nnn), and the event codes each one accepts. |
| [RealCommonBlocks-unresolved.yaml](RealCommonBlocks-unresolved.yaml) | Common blocks shared by the interfaces: S1, A0, D0, M0, R0, P0 and the B-blocks. |
| [ECS-Reports-unresolved.yaml](ECS-Reports-unresolved.yaml) | Report layouts for the ECS reports. |
| [ECS-CommonBlocks-unresolved.yaml](ECS-CommonBlocks-unresolved.yaml) | Record blocks (R-blocks) used by the ECS reports. |
| [DataCatalogue-unresolved.yaml](DataCatalogue-unresolved.yaml) | Data items (DI-nnn): the individual fields, with descriptions, formats and allowed values. |
| [DataTypes-unresolved.yaml](DataTypes-unresolved.yaml) | Data types (DT-nnn) behind the data items: lengths, patterns and enumerations. Types ending in `N` (e.g. `DT-003N-DateTime`) are the nullable versions. |
| [ResponseCodes-unresolved.yaml](ResponseCodes-unresolved.yaml) | Response codes (MSGnnnn, RCPnnnn) used in status messages, e.g. `RCP0000` Message Success. |
| [Examples-unresolved.yaml](Examples-unresolved.yaml) | Example payloads for interfaces and reports. |
| [ISDPublication/](ISDPublication) | The ISD publication API (*Send M16 Data to ECS*). |
| [HistoricVersions/](HistoricVersions) | Resolved, single-file copies of earlier releases (1.8.3, 2.0.1, 2.1.0 and 2.2.1). These are frozen records. |
| [docs/din-history.md](docs/din-history.md) | The MHHS Programme design changes (DINs) behind the 1.x versions of the specs. |

## Versions and releases

- Each release is developed on a branch named after its version, e.g. `v2.3.1`, and merged into `main` by pull request.
- Merging creates or updates the matching tag and [GitHub release](https://github.com/elexon-data/dip-api-documentation/releases).
  Use a tag to see the specs exactly as they were at that release.
- The version of the main API is in `info.version` of `SubmitEvents-unresolved.yaml`. The other files carry
  their own version numbers, which only change when that file changes.

## Change history

Each file starts with a comment block that records its changes, newest first:

```
# <version> <dd/mm/yyyy>  <reference>  <description>
```

- **2.0.1 onwards** (post go-live): the reference is an Elexon change reference (Azure DevOps work item or DCAB number).
- **1.x** (MHHS Programme, up to 1.8.3 in September 2024): the reference is a Design Issue Notification, e.g. `DIN-893`.
  Every implemented DIN that changed the specs is listed in [docs/din-history.md](docs/din-history.md), with the issue
  as it was raised and the solution, and a sortable copy in [docs/din-history.csv](docs/din-history.csv).

These history blocks are YAML comments, so they're visible in the source files here but not on the documentation site.

## Working with the specs locally

You need Node.js. [Redocly CLI](https://redocly.com/docs/cli/) (v1) resolves the files into a single spec and renders it:

```bash
# resolve all the $refs into one file
npx @redocly/cli@1 bundle SubmitEvents-unresolved.yaml -o build/bundled.yaml

# render it as a standalone HTML page
npx @redocly/cli@1 build-docs build/bundled.yaml -o build/dip-api.html
```

`build/` is ignored by git.

Every push runs `redocly bundle` on all the `*-unresolved.yaml` files (see [validate.yml](.github/workflows/validate.yml)),
so a broken `$ref` or a YAML error fails the check before it can be merged.

## Questions and feedback

Contact the DIP Manager at DIPManager@elexon.co.uk.
