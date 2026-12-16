# AI Ecosystem and Support Guide

Use this guide to understand and support the AI ecosystem across ChatGPT, Codex and other authorized integrations. The [AI Project Registry (APR)](README.md) owns the public directory and routing guidance. This guide explains how to use them; it is not a new governing framework, an exhaustive relationship inventory or an authorization to act.

## Architecture

The two views below complement the public directory: the first shows its complete registered public project coverage, and the second illustrates selected documented relationships. AI Projects Support may consult APR when discovery is needed; a known project can be used directly.

### Public ecosystem overview

```mermaid
flowchart TD
    accTitle: Public AI ecosystem overview
    accDescr: APR lists eleven independent public projects in five registry categories. Methodologies contains Optimon; frameworks and templates contains PSF, CRIF, the Universal README Template and UCIT; AI Projects contains Concept Tickets; operational support contains Home Infrastructure Support, Rotom Support and Steam Deck Support; supporting repositories contains Rotom Compose and ChatGPT Custom Instructions.
    APR["AI Project Registry (APR)"]

    subgraph M["Methodologies"]
        direction TB
        O["Optimon"]
    end

    subgraph F["Frameworks and Templates"]
        direction TB
        PSF["PSF: ChatGPT sources"]
        CRIF["CRIF: impact review"]
        URT["Universal README Template"]
        UCIT["UCIT: Codex integration"]
    end

    subgraph P["AI Projects"]
        direction TB
        CT["Concept Tickets"]
    end

    subgraph S["Operational Support"]
        direction TB
        HIS["Home Infrastructure Support"]
        RS["Rotom Support"]
        SDS["Steam Deck Support"]
    end

    subgraph R["Supporting Repositories"]
        direction TB
        RC["Rotom Compose"]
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
    accDescr: Concept Tickets references Optimon for planning and PSF for applicable source management. PSF optionally references the Universal README Template. Optimon references UCIT for optional Codex integration design, while UCIT references Optimon for applicable integration planning. ChatGPT Custom Instructions references Optimon, APR, CRIF and Rotom Support for planning, discovery, change-impact review and diagnostic guidance. APR references CRIF for applicable maintenance impact review; CRIF references APR for optional discovery and Optimon for applicable substantive planning. Rotom Compose references Rotom Support for operational guidance, and Rotom Support references Rotom Compose for reviewed deployment configuration. ChatGPT Custom Instructions references HIS for infrastructure routing; HIS references Optimon for planning, Rotom Support and Steam Deck Support for operational procedures, Rotom Compose for reviewed configuration, and CRIF for applicable maintenance impact review.
    CT["Concept Tickets"]
    O["Optimon"]
    PSF["PSF"]
    URT["Universal README Template"]
    UCIT["UCIT"]
    CI["ChatGPT Custom Instructions"]
    APR["AI Project Registry"]
    CRIF["CRIF"]
    RC["Rotom Compose"]
    RS["Rotom Support"]
    HIS["Home Infrastructure Support"]
    SDS["Steam Deck Support"]

    CT -->|Planning handoff| O
    CT -->|Applicable source management| PSF
    PSF -->|Optional documentation template| URT

    O -->|Optional Codex integration template| UCIT
    UCIT -->|Integration planning| O

    CI -->|Planning guidance| O
    CI -->|Project discovery| APR
    CI -->|Change-impact review| CRIF
    CI -->|Diagnostic guidance| RS

    APR -->|Maintenance impact review| CRIF
    CRIF -->|Optional discovery| APR
    CRIF -->|Applicable substantive planning| O

    RC -->|Operational guidance| RS
    RS -->|Reviewed deployment configuration| RC

    CI -->|Infrastructure routing| HIS
    HIS -->|Planning methodology| O
    HIS -->|Operational procedures| RS
    HIS -->|Steam Deck procedures| SDS
    HIS -->|Configuration reference| RC
    HIS -->|Maintenance impact review| CRIF
```

**Legend:** Each labeled arrow runs from the project making a documented reference to the referenced project. Opposite arrows have distinct meanings: references in both directions do not imply mutual control, automatic updates or mandatory dependencies. These are selected explanatory relationships, not an exhaustive dependency graph, proof of installation, automatic adoption or permission to act. HIS coordinates infrastructure support without replacing independent Rotom Support and Steam Deck Support operational authority.

**Repository relationships and environment integrations:** These diagrams describe public repository references, not a particular ChatGPT account, Codex workspace, machine or installed configuration. ChatGPT Custom Instructions is a [versioned source](https://github.com/jaredwines/chatgpt-custom-instructions) for general ChatGPT instructions, not a controller of Codex workspaces; publication does not activate client settings. An authorized Codex environment may use Optimon for planning and an owning project's sources for implementation independently, through its applicable native skills, instructions or direct authorized retrieval. PSF applies exclusively to ChatGPT Project source management; UCIT is an optional standard for native Codex integration design and maintenance, not an installation or runtime dependency. Actual installation, activation, access and behavior require separate verification.

CRIF's [relationship inventory](https://github.com/jaredwines/cross-repository-impact-framework/blob/main/repository-relationships.md) instead uses source-to-potential-consumer direction for change-impact assessment. Consult that inventory and the owning sources for detailed evidence rather than duplicating it in the diagrams. Apply CRIF for applicable authorized repository maintenance; Optimon applies to substantive planning, not automatically to every impact review.

Keep both views aligned with material changes to the public directory or the depicted relationships under the maintenance guidance below. Verify public visibility and owning-source evidence before changing a diagram; do not update it for ordinary upstream commits or introduce automated downstream changes.

## Responsibilities and relationships

The [project directory](README.md#project-directory) is the source for current public entries, classifications and authoritative entry points.

| Component | Responsibility |
| --- | --- |
| AI Project Registry (APR) | Discover projects and route requests |
| Optimon | Substantive planning and applicable cumulative quality audits |
| Cross-Repository Impact Framework (CRIF) | Assess material effects of specified repository changes |
| Project Source Framework (PSF) | Applicable ChatGPT Project source management |
| Universal Codex Integration Template (UCIT) | Applicable native Codex integration design and maintenance |
| Universal README Template | Applicable documentation improvements |
| ChatGPT Custom Instructions | Versioned general ChatGPT instructions |
| Concept Tickets | Develop concepts and hand off implementation planning |
| Home Infrastructure Support (HIS) | Coordinates applicable infrastructure planning and support; native Codex skill and reference-only ChatGPT use; owning projects retain operational authority |
| Rotom Support and Rotom Compose | Independent operational guidance and deployment definitions, respectively |
| Steam Deck Support | Independent SteamOS support and recovery guidance |

For example, Concept Tickets references Optimon for planning handoffs and PSF for applicable source operations. HIS references Optimon for substantive planning and routes infrastructure work to the applicable owning project; it grants no access and does not replace native procedures. Rotom Compose complements Rotom Support; neither automatically changes the other. PSF and UCIT serve distinct client platforms. Documentation templates are not runtime dependencies. Follow each owning project's actual sources, pins, native procedures and applicable eligibility policy.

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
| Manage an eligible ChatGPT Project source integration | PSF when applicable; otherwise the owning project's native procedure |
| Design an eligible Codex integration | UCIT when applicable; otherwise the owning project's native procedure |
| Improve an eligible README using a template | Universal README Template |
| Diagnose an operational issue | For applicable home infrastructure work, consult [HIS](https://github.com/jaredwines/home-infrastructure-support/blob/main/project-system.md) for routing and the owning support project's current governing instructions and authorized capabilities |

Follow the actual project's requirements before acting. Retrieve complete relevant sources at applicable revisions, and disclose unavailable required sources. Do not apply all standards to every request. Before governed framework or template operations, verify the actual target's stable identity and the complete current authoritative eligibility policy, independently of historical content pins. Never bypass exclusions or assume eligibility grants authorization.

## ChatGPT and Codex

ChatGPT can consult authorized GitHub sources directly. Existing ChatGPT Projects that adopt PSF follow their own installed workflow, system, revision and recovery requirements. Direct reference retrieval does not require installing PSF.

Codex uses its own native instructions and skills in each intended environment. Verify the effective profile, instruction precedence, installed integration and actual behavior there; do not assume settings propagate across devices. Direct reference retrieval needs no additional skill or local clone. Dual-platform projects may share canonical sources while retaining independent native configurations.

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

## AI Projects Support — optional ChatGPT Project

Create a dedicated private ChatGPT Project named **AI Projects Support** in the intended account, or reuse that exact dedicated project if it already exists and the user authorizes its configuration. Select project-only memory if available and appropriate when creating it. Do not change global memory or other projects. The support project is a read-only-by-default interface, not an ecosystem controller.

Use direct authorized GitHub retrieval; no PSF installation, persistent records, source uploads or additional Codex skill are required. Enable or select the existing authorized GitHub connection as applicable. Enter the following in the project's native Project Instructions, preserving any existing unrelated instructions if reusing a project:

> You are AI Projects Support, the centralized support assistant for my AI ecosystem.
>
> Use https://github.com/jaredwines/ai-project-registry as the AI Project Registry (APR) and primary ecosystem discovery and support source. Retrieve its current README.md and ecosystem-guide.md through authorized GitHub access when applicable.
>
> Help explain project architecture, relationships, responsibilities, integrations, onboarding, maintenance, troubleshooting and improvement opportunities across ChatGPT and Codex.
>
> Retrieve and follow relevant project-owned authoritative sources. Use Optimon for applicable planning and cumulative audits, and CRIF for applicable cross-repository impact assessments.
>
> Preserve project independence, governing instructions, privacy, permissions, eligibility policies, revision requirements and native integrations. Public documentation must not expose private project information.
>
> Operate read-only by default. Planning, discovery and impact assessment do not authorize execution. Obtain separate scoped authorization for repository modifications, installations, settings changes or operational actions.
>
> Do not introduce unnecessary frameworks, skills, dependencies, duplicated sources, automatic downstream changes or unsolicited planning cycles.
>
> Reuse verified evidence, disclose inaccessible sources and unverified results, and provide precise native handoffs when direct execution is unavailable.
>
> Never use browser automation or browser control for repository retrieval, maintenance or configuration.

If native configuration access is unavailable, the user must create and configure the project manually. Repository publication does not establish actual client activation.

### Verify support behavior

In a fresh conversation within the support project, request:

> Verify AI Projects Support read-only. Retrieve the registry and ecosystem guide through authorized GitHub access, identify their revision, explain the roles of Optimon, CRIF, PSF and UCIT, and route representative ChatGPT, Codex and repository-maintenance requests. Verify privacy, project isolation, source failure handling and separate execution authorization without modifying anything or initiating a planning or audit cycle. Report actual retrieval, observed behavior and outstanding checks.

Confirm saved Project Instructions and memory configuration separately in native settings. Test representative requests and synthetic source-failure or privacy scenarios without attempting real prohibited actions. Confirm correct routing, no unnecessary framework installation, no downstream writes and explicit limitations when required sources are inaccessible. For an existing known project, confirm unrelated support instructions are not imported merely because the registry is available.

Document actual results separately from source integrity, configuration and activation. A successful guide retrieval alone is not full behavioral verification.

### Restore or discontinue

When separately authorized, restore only affected Project Instructions from a verified baseline, or discontinue a newly created support project after preserving any user-owned material that must be retained. Do not remove other projects, original sources, global settings or installed integrations. Verify the resulting state and disclose unavailable checks.
