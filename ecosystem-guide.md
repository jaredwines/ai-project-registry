# AI Ecosystem and Support Guide

Use this guide to understand and support the AI ecosystem across ChatGPT, Codex and other authorized integrations. The [AI Project Registry (APR)](README.md) owns the public directory and routing guidance. This guide explains how to use them; it is not a new governing framework, an exhaustive relationship inventory or an authorization to act.

## Architecture

The two views below complement the public directory: the first shows its complete registered public project coverage, and the second illustrates selected documented relationships. AI Ecosystem Hub may consult APR when discovery is needed; a known project can be used directly.

### Public ecosystem overview

```mermaid
flowchart TD
    accTitle: Public AI ecosystem overview
    accDescr: APR lists thirteen public projects in five registry categories. Methodologies contains Optimon; frameworks and templates contains deprecated PSF for recovery, CRIF, the Universal README Template and UCIT; AI Projects contains Concept Tickets and AI Ecosystem Hub; operational support contains HIS, archived Rotom Support, and deprecated SS retained as a migration source pending archive; supporting repositories contains Home Infrastructure Automation (HIA), Home Infrastructure Compose (HIC) and ChatGPT Custom Instructions.
    APR["AI Project Registry (APR)"]

    subgraph M["Methodologies"]
        direction TB
        O["Optimon"]
    end

    subgraph F["Frameworks and Templates"]
        direction TB
        PSF["PSF: deprecated recovery reference"]
        CRIF["CRIF: impact review"]
        URT["Universal README Template"]
        UCIT["UCIT: Codex integration"]
    end

    subgraph P["AI Projects"]
        direction TB
        CT["Concept Tickets"]
        HUB["AI Ecosystem Hub"]
    end

    subgraph S["Operational Support"]
        direction TB
        HIS["Home Infrastructure Support"]
        RS["RS: archived historical source"]
        SDS["SS: deprecated; archive pending"]
    end

    subgraph R["Supporting Repositories"]
        direction TB
        HIA["Home Infrastructure Automation (HIA)"]
        HIC["Home Infrastructure Compose (HIC)"]
        CI["ChatGPT Custom Instructions"]
    end

    APR -->|Lists| M
    APR -->|Lists| F
    APR -->|Lists| P
    APR -->|Lists| S
    APR -->|Lists| R
```

**Legend:** A box is a public project, a group is a directory category, and a labeled arrow from APR indicates directory navigation. The categories and project names, including expanded abbreviations, are defined in the [project directory](README.md#project-directory) and the responsibilities table below. These arrows do not indicate authority, execution permission or runtime dependencies.

### Selected project relationships

```mermaid
flowchart TD
    accTitle: Selected public project relationships
    accDescr: Concept Tickets references Optimon for planning. PSF is deprecated and retains historical references to the Universal README Template. Optimon references UCIT for optional Codex integration design, while UCIT references Optimon for applicable integration planning. ChatGPT Custom Instructions references Optimon, APR, CRIF and Rotom Support for planning, discovery, change-impact review and diagnostic guidance. APR references CRIF for applicable maintenance impact review; CRIF references APR for optional discovery and Optimon for applicable substantive planning. HIC and Rotom Support retain historical cross-references for recovery and reviewed Compose configuration; RS is archived and not current operational guidance. HIA references HIC as its planned Compose source; its deployment remains fail-closed. HIS references HIA for Ansible automation, Optimon for planning, Rotom Support for unverified historical recovery context, and SS for historical migration provenance; HIS owns current Steam Deck procedures. AI Ecosystem Hub references APR for discovery, Optimon for planning, CRIF for impact assessment and HIS for infrastructure routing.
    CT["Concept Tickets"]
    O["Optimon"]
    PSF["PSF: deprecated"]
    URT["Universal README Template"]
    UCIT["UCIT"]
    CI["ChatGPT Custom Instructions"]
    APR["AI Project Registry"]
    CRIF["CRIF"]
    HIA["Home Infrastructure Automation (HIA)"]
    HIC["Home Infrastructure Compose (HIC)"]
    RS["RS: archived historical source"]
    HIS["Home Infrastructure Support"]
    SDS["Steam Deck Support"]
    HUB["AI Ecosystem Hub"]

    CT -->|Planning handoff| O
    PSF -->|Historical template reference| URT

    O -->|Optional Codex integration template| UCIT
    UCIT -->|Integration planning| O

    CI -->|Planning guidance| O
    CI -->|Project discovery| APR
    CI -->|Change-impact review| CRIF
    CI -->|Diagnostic guidance| RS

    APR -->|Maintenance impact review| CRIF
    CRIF -->|Optional discovery| APR
    CRIF -->|Applicable substantive planning| O

    HIC -->|Historical recovery context| RS
    RS -->|Historical configuration reference| HIC
    HIA -->|Planned Compose source| HIC

    CI -->|Infrastructure routing| HIS
    HIS -->|Planning methodology| O
    HIS -->|Unverified historical recovery context| RS
    HIS -->|Historical migration provenance| SDS
    HIS -->|Configuration reference| HIC
    HIS -->|Ansible automation reference| HIA
    HIS -->|Maintenance impact review| CRIF

    HUB -->|Project discovery| APR
    HUB -->|Planning methodology| O
    HUB -->|Change-impact review| CRIF
    HUB -->|Infrastructure routing| HIS
```

**Legend:** Each labeled arrow runs from the project making a documented reference to the referenced project. Opposite arrows have distinct meanings: references in both directions do not imply mutual control, automatic updates or mandatory dependencies. These are selected explanatory relationships, not an exhaustive dependency graph, proof of installation, automatic adoption or permission to act. HIS coordinates infrastructure support and owns current Steam Deck procedures; RS is archived and SS is deprecated pending archive, both retained as historical sources.

**Repository relationships and environment integrations:** These diagrams describe public repository references, not a particular ChatGPT account, Codex workspace, machine or installed configuration. ChatGPT Custom Instructions is a [versioned source](https://github.com/jaredwines/chatgpt-custom-instructions) for general ChatGPT instructions, not a controller of Codex workspaces; publication does not activate client settings. An authorized Codex environment may use Optimon for planning and an owning project's sources for implementation independently, through its applicable native skills, instructions or direct authorized retrieval. PSF is a deprecated historical ChatGPT Project source framework, retained for recovery rather than new installations; UCIT is an optional standard for native Codex integration design and maintenance, not an installation or runtime dependency. Actual installation, activation, access and behavior require separate verification.

CRIF's [relationship inventory](https://github.com/jaredwines/cross-repository-impact-framework/blob/main/repository-relationships.md) instead uses source-to-potential-consumer direction for change-impact assessment. Consult that inventory and the owning sources for detailed evidence rather than duplicating it in the diagrams. Apply CRIF for applicable authorized repository maintenance; Optimon applies to substantive planning, not automatically to every impact review.

Keep both views aligned with material changes to the public directory or the depicted relationships under the maintenance guidance below. Verify public visibility and owning-source evidence before changing a diagram; do not update it for ordinary upstream commits or introduce automated downstream changes.

## Responsibilities and relationships

The [project directory](README.md#project-directory) is the source for current public entries, classifications and authoritative entry points.

| Component | Responsibility |
| --- | --- |
| AI Project Registry (APR) | Discover projects and route requests |
| Optimon | Substantive planning and applicable cumulative quality audits |
| Cross-Repository Impact Framework (CRIF) | Assess material effects of specified repository changes |
| Project Source Framework (PSF) | Deprecated historical source framework; existing-installation preservation and authorized removal/recovery only |
| Universal Codex Integration Template (UCIT) | Applicable native Codex integration design and maintenance |
| Universal README Template | Applicable documentation improvements |
| ChatGPT Custom Instructions | Versioned general ChatGPT instructions |
| Concept Tickets | Develop concepts and hand off implementation planning |
| AI Ecosystem Hub | General-purpose assistant through capable native clients for questions, integration, planning and improvement; independent owning sources and authorization remain authoritative |
| Home Infrastructure Support (HIS) | Coordinates applicable infrastructure planning and support; native Codex skill and reference-only ChatGPT use; owning projects retain operational authority |
| Home Infrastructure Automation (HIA) | Ansible inventories and playbooks; current checks are limited and Compose/recovery entry points remain fail-closed |
| Archived Rotom Support and Home Infrastructure Compose (HIC) | Historical recovery records and reviewed deployment definitions, respectively |
| Steam Deck Support (SS) | Deprecated historical SteamOS source; current procedures transferred to HIS; archive pending |

For example, Concept Tickets references Optimon for planning handoffs and uses its own native source contract. Concept Tickets and Hub no longer install PSF. HIS references Optimon for substantive planning and routes infrastructure work to the applicable owning project; it grants no access and does not replace native procedures. HIS references HIA for Ansible automation; HIA currently supports the documented one-host check while its recovery and Compose deployment entry points remain fail-closed. HIA names HIC as the planned Compose source, but no HIA deployment integration is active. HIC complements Rotom Support; neither automatically changes the other. Deprecated PSF is retained for historical recovery; UCIT remains an independent optional native integration standard. Documentation templates are not runtime dependencies. Follow each owning project's actual sources, pins, native procedures and applicable eligibility policy.

For evidence-backed change-impact relationships, consult CRIF's [relationship inventory](https://github.com/jaredwines/cross-repository-impact-framework/blob/main/repository-relationships.md) and [canonical workflow](https://github.com/jaredwines/cross-repository-impact-framework/blob/main/cross-repository-impact-workflow.md). That inventory uses source-to-potential-consumer direction, unlike discovery navigation. A reference is not proof of adoption, active settings or a mandatory update. Do not maintain a second detailed impact inventory here.

## Choose the right route

Use the [registry routing table](README.md#project-installation-routing-and-isolation) for source and installation selection.

| Request | Route |
| --- | --- |
| Explain how projects connect | This guide and relevant owning sources |
| Discover an unfamiliar project | Registry directory |
| Develop or revise an implementation plan | Optimon's [methodology](https://github.com/jaredwines/optimon/blob/main/universal-ai-planning-process.md) |
| Assess cumulative quality or regression risk | Optimon's applicable audit method |
| Assess a specified repository change | CRIF's canonical workflow |
| Manage a ChatGPT Project source integration | Owning project's current procedure; no new PSF adoption. Preserve existing pinned installations pending authorized, verified removal or recovery. |
| Design an eligible Codex integration | UCIT when applicable; otherwise the owning project's native procedure |
| Improve an eligible README using a template | Universal README Template |
| Diagnose an operational issue | For applicable home infrastructure work, consult [HIS](https://github.com/jaredwines/home-infrastructure-support/blob/main/project-system.md) for routing and the owning support project's current governing instructions and authorized capabilities |

Follow the actual project's requirements before acting. Retrieve complete relevant sources at applicable revisions, and disclose unavailable required sources. Do not apply all standards to every request. Before governed framework or template operations, verify the actual target's stable identity and the complete current authoritative eligibility policy, independently of historical content pins. Never bypass exclusions or assume eligibility grants authorization.

## ChatGPT and Codex

ChatGPT can consult authorized GitHub sources directly. PSF is deprecated; any existing pinned ChatGPT installation retains its owning workflow, system, revision and recovery safeguards until separately authorized removal or recovery. Do not install or reactivate it. Direct reference retrieval does not require installing PSF.

Codex uses its own native instructions and skills in each intended environment. Verify the effective profile, instruction precedence, installed integration and actual behavior there; do not assume settings propagate across devices. Direct reference retrieval needs no additional skill or local clone. Dual-platform projects may share canonical sources while retaining independent native configurations.

Other capable AI assistants may use the same project-owned sources through their supported native instruction mechanism. Keep domain behavior and portable records in their owning projects; add only the smallest necessary client adapter, and verify actual instruction loading, tools, permissions and behavior independently. Provider-neutral source content does not imply identical client capabilities or permission enforcement.

Where the owning contract permits, native clients use existing verified canonical checkouts as primary working sources and GitHub for required freshness checks, version history and authorized synchronization. Read governing content at applicable committed revisions, preserve unique local work, and distinguish local writes, commits and verified remote publication. An unavailable required source or freshness check stops affected work; an offline checkout must not be presented as verified current. Do not create checkouts or alter integrations merely to retrieve a source.

For registry discovery setup, see [Installation](README.md#installation) and [Installation Verification](README.md#installation-verification). Do not replace unrelated active instructions or copy whole frameworks into global settings.

## Support and troubleshooting

| Symptom | First checks |
| --- | --- |
| Wrong project or framework selected | Confirm target identity, requested operation and registry routing; then consult owning sources |
| GitHub source unavailable or stale | Check authorized access, exact repository, path and applicable revision; stop affected work if a required source remains unavailable |
| Instructions appear outdated | Compare canonical sources, applicable pins and actual effective client configuration; do not equate a repository commit with activation |
| Integration works on one client but not another | Inspect each intended account or profile independently; follow its native verification guidance |
| Framework eligibility is unclear | Retrieve current canonical policy and verify stable target ID; fail closed on uncertainty |
| Proposed change may affect another repository | Use CRIF with baseline, candidate or published diff and relevant consumer evidence; request separate authorization for remediation |
| Operational access or identity fails | Stop the affected operation; follow the owning project's authorized recovery procedure |

Report actual tool results, source revisions, tested scope, blockers and remaining checks. Prefer a native handoff when a capability is unavailable; never substitute browser automation for required authorized retrieval or configuration. Support explanations are not permission to perform diagnostics, repairs or other operations.

## Maintenance and recovery

For ecosystem improvements, reuse the existing registry and owning projects. Apply Optimon when substantive planning is requested or applicable; do not start unsolicited planning cycles. For authorized repository maintenance where CRIF applies, review material candidate changes before publication when feasible and reconcile actual published changes afterward. Report findings privately. Do not automatically change consumers, propagate revisions or trigger recursive maintenance.

Update the public directory under its [maintenance criteria](README.md#maintenance). Keep the guide aligned with material changes in responsibilities or routing, not ordinary upstream commits. Verify affected links, public visibility and source revisions; preserve meaningful documentation and use guarded revision-aware publication. Use corrective commits against a verified baseline for separately authorized rollback, preserving intervening unrelated changes. Never force-reset a repository to recover a documentation change.

## Privacy and authorization

Public files, HTML comments, diagrams, commit messages and history must not contain private project identities, links, identifiers, source content or sensitive findings. Retrieve nonpublic sources only when explicitly authorized and necessary, keep them in their authorized private context and do not infer them from the public directory. Preserve project-specific restrictions, access controls and native integrations.

Discovery, reading, planning, support and impact assessment never independently authorize execution. Separate permission is required for writes, installations, settings changes, downstream remediation and operational actions. Keep projects' instructions, state and records separate. No additional framework, synchronization service, shared runtime or automatic maintenance is required.

<a id="ai-ecosystem-hub--dedicated-chatgpt-project"></a>

## AI Ecosystem Hub — native AI project

[AI Ecosystem Hub](https://github.com/jaredwines/ai-ecosystem-hub) is the general-purpose native AI assistant for discussing, understanding, integrating and improving the AI ecosystem. It uses APR for on-demand discovery and follows independent project-owned sources. It is read-only by default and grants no operational authority.

For setup, verification and recovery, follow the [Hub README](https://github.com/jaredwines/ai-ecosystem-hub/blob/main/README.md), [project system](https://github.com/jaredwines/ai-ecosystem-hub/blob/main/project-system.md) and [native entry point](https://github.com/jaredwines/ai-ecosystem-hub/blob/main/AGENTS.md) in an existing verified checkout. PSF and its ChatGPT bootstrap were removed at [8b1f261](https://github.com/jaredwines/ai-ecosystem-hub/commit/8b1f261ee66c589b1ac94e0591673cca50f57153). No dedicated ChatGPT Project is required for native operation; repository publication does not establish client activation or removal of private ChatGPT settings.

The Hub replaces the earlier optional AI Projects Support setup guidance, not any existing project or global instruction. Preserve existing native settings and user material; changes to an existing ChatGPT Project require separate scoped authorization. Direct reference retrieval through APR remains available without installing or using the Hub.
