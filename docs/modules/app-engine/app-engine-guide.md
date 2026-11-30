# App Engine & Creator

**Agent:** opencode  
**Date:** 2026-11-08  
**Module:** App Engine / Creator (Low-Code Development)  
**App:** App Engine Studio (AES)  
**Confidence:** high  

---

## Contents


- [Purpose](#purpose)
- [Prerequisites & Setup](#prerequisites--setup)
  - [Required Plugins / Scoped Apps](#required-plugins--scoped-apps)
  - [Guided Setup](#guided-setup)
  - [System Properties to Consider](#system-properties-to-consider)
  - [Cross-Module Dependencies](#cross-module-dependencies)
  - [ACLs Related to Core Tables](#acls-related-to-core-tables)
  - [Breadcrumbs — Enable First](#breadcrumbs--enable-first)
- [The Low-Code Stack](#the-low-code-stack)
- [App Engine Studio (AES)](#app-engine-studio-aes)
- [Flow Designer & Workflow Studio](#flow-designer--workflow-studio)
- [UI Builder & Workspace](#ui-builder--workspace)
- [Scoped Applications](#scoped-applications)
- [Common Mistakes](#common-mistakes)
- [Goals, Benefits & Key Metrics](#goals-benefits--key-metrics)
- [Core Concept Diagrams](#core-concept-diagrams)
  - [Diagram 1: AES Four Experiences (Data → Process → Experience → Security)](#diagram-1-aes-four-experiences-data--process--experience--security)
  - [Diagram 2: Flow Designer Trigger → Action → Subflow](#diagram-2-flow-designer-trigger--action--subflow)
  - [Diagram 3: Scoped App Deployment Pipeline (Dev → Test → Prod)](#diagram-3-scoped-app-deployment-pipeline-dev--test--prod)
  - [Diagram 4: UI Builder / Workspace Component Hierarchy](#diagram-4-ui-builder--workspace-component-hierarchy)
  - [Diagram 5: Low-Code Stack vs Pro-Code Mapping](#diagram-5-low-code-stack-vs-pro-code-mapping)
- [SLAs, Dashboards & Workspaces](#slas-dashboards--workspaces)
  - [SLA Support](#sla-support)
  - [Out-of-Box Dashboards](#out-of-box-dashboards)
  - [Out-of-Box Workspaces](#out-of-box-workspaces)
- [Quiz](#quiz)
- [🎓 Official Learning Resources](#official-learning-resources)
  - [📺 Verified Videos & Playlists](#verified-videos--playlists)
  - [🚀 Quick Start Guide](#quick-start-guide)
  - [🚀 The Authoritative Path](#the-authoritative-path)
- [💡 Memory Aids & Mnemonics](#memory-aids--mnemonics)
  - [Business Rule Types — BAA](#business-rule-types--baa)
  - [Client Script Types — LOCS](#client-script-types--locs)
  - [UI Policy vs Data Policy vs Client Script](#ui-policy-vs-data-policy-vs-client-script)
  - [IRE — Identification Before Reconciliation](#ire--identification-before-reconciliation)
  - [Update Set Conflicts — ARM](#update-set-conflicts--arm)
  - [CMDB — Retire Before Delete](#cmdb--retire-before-delete)
  - [Order vs Priority — Lower = First](#order-vs-priority--lower--first)
  - [Transform Script — Coalesce = Match](#transform-script--coalesce--match)
  - [Debugging — Log First, Then Debug](#debugging--log-first-then-debug)
- [Related Guides](#related-guides)


- [Further learning:](#further-learning)

---

## Purpose

The Creator workflow allows business analysts and "citizen developers" to build applications on the Now Platform without writing deep Java or JavaScript. It democratizes development by providing visual interfaces for data modelling, process automation, and UI design.

---

## Prerequisites & Setup

Before building apps on App Engine / Creator, ensure your ServiceNow environment is configured for low-code development and deployment.

### Required Plugins / Scoped Apps

| Plugin / App | ID | Required? | Notes |
|---|---|---|---|
| **App Engine Studio (AES)** | `com.snc.app_engine_studio` | ✅ Yes | Low-code development environment for scoped apps. |
| **App Engine Management Center (AEMC)** | `com.snc.app_engine_management` | ✅ Yes | Pipeline management: environments, deployment requests, approvals, version tracking. |
| **Flow Designer** | `com.snc.flow_designer` | ✅ Yes | Process automation within AES Data/Process experiences. |
| **UI Builder** | `com.snc.ui_builder` | ✅ Yes | Configurable Workspaces and portal pages within AES Experience experience. |
| **Application Repository** | `com.snc.app_repository` | ✅ Yes | Central versioned artifact store; publish app versions from dev, install on test/prod. |
| **IntegrationHub** | `com.glide.integrationhub` | Conditional | Required if app integrations use spokes/Flow actions. |
| **Agile Development** | `com.snc.agile` | Conditional | For Agile planning/tracking labs. |

### Guided Setup

App Engine does not have a traditional Guided Setup wizard. Configuration steps:

1. **Verify App Engine subscription**: Confirm your contract includes App Engine; AES requires a subscription.
2. **Activate required plugins**: System Definition > Plugins > Activate `com.snc.app_engine_studio`, `com.snc.app_engine_management`, `com.snc.flow_designer`, `com.snc.ui_builder`, `com.snc.app_repository`.
3. **Provision deployment environments**: Configure dev → test → staging → prod instances in AEMC > Pipelines and Deployments > Environments.
4. **Set up source control (optional but recommended)**: Link scoped apps to Git repos (non-production instances only).
5. **Create pipelines in AEMC**: Define deployment order, approvals, and environment targets.

### System Properties to Consider

| Property | Default | Description |
|---|---|---|
| `glide.aes.enabled` | `true` | Enables App Engine Studio features. |
| `glide.aemc.pipeline.enabled` | `true` | Enables pipeline management in AEMC. |
| `glide.scoped.acl.restricted` | `true` | Enforces scoped ACL restrictions; disable only if you trust all code. |
| `glide.sys.update_sets.commit_validation` | `true` | Validates update sets before commit to production. |

### Cross-Module Dependencies

| Dependent Module | Why It Matters | Integration Point |
|---|---|---|
| **Task / CMDB** | Custom tables often extend `task` or `cmdb_ci` | `sn_sales_account` etc. extend `task` |
| **Flow Designer** | Process logic inside AES Process experience | Flow actions trigger AES table updates |
| **UI Builder** | Workspace/Portal experience for AES apps | `sc_palette`, `sc_category` etc. |
| **Service Catalog** | AES apps can surface catalog items | `sc_cat_item`, `sc_cat_item_producer` |

### ACLs Related to Core Tables

| Table | Key ACLs | Typical Roles |
|---|---|---|
| `x_*` (custom scoped app tables) | `create`, `read`, `write`, `delete` | Scoped app roles / `admin` |
| `task` | `read`, `read` (limited write) | `admin`, `sn_task_admin` |
| `cmdb_ci` | `read`, `read` (limited write) | `admin`, `cmdb_admin` |
| `sys_app` | `read`, `read` | `admin`, `sn_app_admin` |
| `sys_scope` | `read`, `read` | `admin`, `security_admin` |

**Tip:** Scoped app tables are isolated to their scope. Grant ACLs per scope/role rather than using global `admin` ACLs for custom apps.

### Breadcrumbs — Enable First

1. **Activate AES plugin**: System Definition > Plugins > Activate `com.snc.app_engine_studio` (requires `admin` role).
2. **Access App Engine Studio**: Navigate to All > App Engine Studio > verify AES home page loads.
3. **Configure AEMC environments**: Pipelines and Deployments > Environments > add dev, test, staging, production instances.
4. **Create Application Repository**: Publish your first scoped app version from dev to Application Repository.
5. **Verify roles**: Ensure developers have `sn_app_developer` (or equivalent) and testers/reviewers have read access.

---

## The Low-Code Stack

| Tool | Purpose | Equivalent in Pro-Code |
|-------|----------|----------------------|
| **Data Model** | Defining tables and fields | SQL / Schema Design |
| **Flow Designer** | Designing the logic/process | Python / JavaScript / Java |
| **UI Builder** | Designing the screen/portal | HTML / CSS / React |
| **AES** | The "Workbench" for all the above | IDE (VS Code / IntelliJ) |

---

## App Engine Studio (AES)

AES is the unified environment for building apps. It breaks the process into four "Experiences":
1. **Data:** Define tables, columns, and relationships.
2. **Process:** Create flows, subflows, and approvals.
3. **Experience:** Build portals, workspaces, or mobile apps.
4. **Security:** Set roles and ACLs.

---

## Flow Designer & Workflow Studio

Flow Designer is the heart of modern ServiceNow automation. 

- **Triggers:** What starts the flow? (e.g., Record Created, Scheduled, API Call).
- **Actions:** What does the flow do? (e.g., Update Record, Send Email, IntegrationHub call).
- **Subflows:** Reusable chunks of logic (e.g., "Validate Employee Identity") called by multiple flows.
- **Data Stream Actions:** For processing large amounts of data from an API in batches.

🚀 **Interview Insight:** If asked about "Workflow vs Flow Designer," say: *"Workflows are legacy (graphical, state-based); Flow Designer is the modern standard (linear, action-based, and integration-ready via IntegrationHub)."*

---

## UI Builder & Workspace

UI Builder is the tool used to create **Configurable Workspaces**. 
- **Components:** Pre-built widgets (Lists, Forms, Data Visualizations).
- **Events:** "When user clicks X, do Y."
- **Client State:** Holding data on the screen without hitting the server.

---

## Scoped Applications

Every app built in AES is a **Scoped App**.
- **Isolation:** Prevents a custom app from accidentally breaking a core system function.
- **Deployment:** Packaged as an app for easy installation via the App Repo or Update Sets.
- **Namespace:** All tables start with `x_` (e.g., `x_company_hr_app_table`).

---

## Common Mistakes

- **Using Scripting instead of Flow Designer:** Writing a 50-line Business Rule when a 5-step Flow would be easier to maintain.
- **Creating too many tables:** Not utilizing the `task` table or `cmdb_ci` for shared attributes.
- **Hardcoding Sys-IDs:** Using a specific ID in a flow instead of a system property or reference.

---

## Goals, Benefits & Key Metrics

App Engine / Creator is measured on development speed, quality, and reuse — the core promise of low-code. These KPIs track how well the platform turns business needs into working apps.

| Business Goal | Benefit App Engine Provides | Key Metric | Example Target Value |
|---------------|----------------------------|------------|----------------------|
| Ship apps faster | Visual dev (AES) beats hand-coding from scratch | **Time-to-Market** (idea → production) | < 6 weeks for standard app |
| Empower citizen developers | Drag-and-drop data/process/UI; no Java/JS required | **Citizen Dev Adoption** (active builders ÷ licensed) | 50%+ of business analysts |
| Build once, reuse everywhere | Subflows, components, templates, scoped app packages | **Reuse Rate** (flows/components used ≥3×) | 60%+ of new flows |
| Move from dev to prod reliably | App Repo + pipeline environments (dev→test→staging→prod) | **Deployment Frequency** (successful deploys / month) | 4–8 per app |
| Apps don't break the platform | Scoped isolation prevents collisions with core tables | **Scope Violations** (cross-scope writes blocked) | 0 in production |
| Apps are actually used | Workspace/Portal adoption by end users | **User Adoption** (active users ÷ target users) | 70%+ within 90 days |
| Low maintenance burden | Flows over scripts; one place to change logic | **Maintenance Tickets / App** (per quarter) | < 3 |
| Quality stays high | Automated flows with validation; fewer manual steps | **Defect Leakage** (bugs found in prod ÷ total) | < 5% |
| Dev→Prod pipeline is smooth | Update Sets + App Repo; no manual XML shuffling | **Pipeline Success Rate** (clean installs ÷ installs) | 95%+ |
| Compliance with security policy | Roles/ACLs defined in the Security experience | **ACL Coverage** (apps with defined access control) | 100% of production apps |

**How to measure in ServiceNow:** Track app metrics in **App Engine Studio > App Analytics** (or the app's own dashboard). Monitor **Flow Designer > Flow Log** for failures. Use **Application Repository** install history for deployment frequency. Check **System Diagnostics > Stats** for transaction performance of custom apps. Report on scoped table usage via **System Definition > Tables & Columns**.

---

## Core Concept Diagrams

### Diagram 1: AES Four Experiences (Data → Process → Experience → Security)

```mermaid
graph TD
    D[Data Experience Tables and  columns and  relationships] --> P[Process Experience Flows and  subflows and  approvals]
    P --> E[Experience Experience Portals and  Workspaces and  Mobile]
    E --> S[Security Experience Roles and  ACLs and  policies]
    S --> D

    subgraph Output
        O[Scoped App x_ namespace and  App Repo package]
    end

    D --> O
    P --> O
    E --> O
    S --> O

    style D fill:#e3f2fd,color:#000
    style P fill:#fff3e0,color:#000
    style E fill:#e1f5e1,color:#000
    style S fill:#f3e5f5,color:#000
```

### Diagram 2: Flow Designer Trigger → Action → Subflow

```mermaid
flowchart TD
    Trig[Trigger Record Created  or  Scheduled  or  API] --> Cond{Condition}
    Cond -->|Yes| Act1[Action 1 Update record]
    Act1 --> Act2[Action 2 Send email]
    Act2 --> Sub[Subflow Reusable chunk]
    Sub --> Act3[Action 3 IntegrationHub spoke]
    Act3 --> Done[Record updated]
    Cond -->|No| Skip[Skip branch]

    style Trig fill:#e3f2fd,color:#000
    style Sub fill:#fff3e0,color:#000
    style Done fill:#e1f5e1,color:#000
```

### Diagram 3: Scoped App Deployment Pipeline (Dev → Test → Prod)

```mermaid
graph LR
    Dev[Dev instance AES build] --> Repo[Application Repository Publish version]
    Repo --> Test[Test instance Install  plus  verify]
    Test --> Staging[Staging instance UAT]
    Staging --> Prod[Production instance Install from App Repo]

    style Prod fill:#ffebee,color:#000
    style Repo fill:#e3f2fd,color:#000
```

### Diagram 4: UI Builder / Workspace Component Hierarchy

```mermaid
graph TD
    Page[Workspace Page JSON config] --> Panel1[Panel colon  List]
    Page --> Panel2[Panel colon  Form]
    Page --> Panel3[Panel colon  Detail]

    Panel1 --> Comp1[Component colon  Data Table]
    Panel1 --> Comp2[Component colon  Filter]

    Panel2 --> Comp3[Component colon  Field Group]
    Panel2 --> Comp4[Component colon  Button]
    Comp4 -->|Event| Server[Server script  or  API call]
    Server -->|Client state update| Comp3

    style Page fill:#e3f2fd,color:#000
    style Comp4 fill:#fff3e0,color:#000
```

### Diagram 5: Low-Code Stack vs Pro-Code Mapping

```mermaid
graph LR
    AES[App Engine Studio Workbench] --> IDE[IDE colon  VS Code  or  IntelliJ]
    DM[Data Model Tables  and  columns] --> SQL[SQL  or  Schema]
    FD[Flow Designer Logic  and  process] --> JS[JavaScript  or  Python]
    UB[UI Builder Screens  and  portals] --> HTML[HTML  or  CSS  or  React]

    style AES fill:#e3f2fd,color:#000
    style FD fill:#fff3e0,color:#000
    style UB fill:#e1f5e1,color:#000
```

---

## SLAs, Dashboards & Workspaces

### SLA Support

App Engine / Creator apps are built on custom scoped tables (e.g., `x_*`) that can extend `task` or other base tables. When they extend `task`, they inherit `task_sla` support — SLAs can be applied to app records just like any other task-based record.

| SLA Area | What It Tracks | Typical Target |
|----------|---------------|----------------|
| App record processing | Time from record creation to first status change | Per business process |
| Approval SLAs | Time from approval request to decision | < 48 hours |
| Task completion | Time from task creation to `Resolved` | Per app workflow |

**How to use `task_sla`:**
- Attach SLA definitions to custom app tables that extend `task`
- Track breach risk via `stage`, `has_breached`, and `business_duration` fields
- Configure SLA business rules to escalate when app records approach thresholds
- App Engine Studio apps can reference SLAs via Flow Designer actions (e.g., "Check SLA Status")

**Note:** App Engine itself does not ship OOTB SLA definitions — they are created per app. The SLA framework is inherited from the core `task` table.

### Out-of-Box Dashboards

App Engine does not ship OOTB dashboards for custom apps. Instead, each app can have its own analytics dashboard built with UI Builder or Workspace components:

| Dashboard | Purpose | Where to Find It |
|-----------|---------|------------------|
| **App Analytics** | Built-in app usage and performance metrics | App Engine Studio > App Analytics |
| **Flow Designer Dashboard** | Flow execution counts, failures, and performance | Flow Designer > Dashboard |
| **Custom App Dashboards** | Per-app KPIs built with UI Builder / Workspace | Inside each app's Workspace |

**Key metrics surfaced:** app adoption, flow success/failure rates, deployment frequency, user activity, and transaction performance.

### Out-of-Box Workspaces

App Engine uses **Workspace Builder** to create configurable Workspaces for custom apps:

| Workspace | Purpose | Path |
|-----------|---------|------|
| **App Engine Studio Workspace** | Central hub for builders: app creation, deployment, analytics | All > App Engine Studio > Workspace |
| **Custom App Workspaces** | Per-app workspaces built with UI Builder | Inside each app (via Experience experience) |

**Breadcrumb path:** `All > App Engine Studio > Workspace`. From here you access the app catalog, deployment pipelines, and analytics. Custom workspaces are built in the **Experience** experience of AES using UI Builder components.

---

## Quiz

1. What is the difference between a Flow and a Subflow?
<details><summary>Answer</summary>A Flow is a top-level process triggered by an event; a Subflow is a reusable piece of logic called by one or more flows.</details>

2. Why are Scoped Applications preferred over Global applications?
<details><summary>Answer</summary>They provide isolation (preventing collisions), better security, and easier deployment/uninstallation.</details>

3. What is the purpose of the "Experience" section in AES?
<details><summary>Answer</summary>It is where you define how the user interacts with the app, whether via a Portal, a Workspace, or a Mobile app.</details>

---

---

---

## 🎓 Official Learning Resources

To avoid unofficial or outdated content, always use these validated official ServiceNow sources:

### 📺 Verified Videos & Playlists

### Quick Start Guide
For those new to the module, we recommend starting with this official overview:
<div style="text-align: center; margin: 1.5rem 0;">
  <iframe width="560" height="315" src="https://www.youtube.com/embed/KO7WangGeg4" title="App Engine Studio Beginner Overview" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>
Fallback link: [App Engine Studio Official Overview](https://www.youtube.com/watch?v=KO7WangGeg4)


- [App Engine Studio | Overview](https://www.youtube.com/watch?v=KO7WangGeg4)
- [Getting Started on App Engine Studio](https://www.youtube.com/watch?v=4rCR9gBBRSQ)
- [What is App Engine Studio?](https://www.youtube.com/watch?v=f8Z-RgicTNs)
- [Building an app template with AES](https://www.youtube.com/watch?v=cRBP0AGWRh8)

### The Authoritative Path
1. **Now Learning (Structured Training)**
   - The only official source for certification paths and structured video courses.
   - [Go to Now Learning Portal](https://nowlearning.com/) $\rightarrow$ Search for "App Engine Studio"
   
2. **Product Documentation (Technical Reference)**
   - The definitive source for every table, field, and OOB behavior.
   - [ServiceNow Product Documentation](https://docs.servicenow.com/) $\rightarrow$ Search for "App Engine Studio"

## Memory Aids & Mnemonics

<details markdown="1">
<summary>💡 Click to reveal mnemonics & memory aids</summary>

### Business Rule Types — BAA
| Mnemonic | Type | When It Runs | Use Case |
|----------|------|--------------|----------|
| **B**efore | before | Before DB write | Validate/modify data, cancel save (`abort = true`) |
| **A**fter | after | After DB write | Create related records, send notifications |
| **A**sync | async | After commit (separate thread) | Long-running tasks — emails, REST calls, integrations |

**Remember:** **BAA** = Before, After, Async — and they run in that order.

---

### Client Script Types — LOCS
| Mnemonic | Type | When It Runs | Use Case |
|----------|------|--------------|----------|
| **L**oad | onLoad | Form opens | Set defaults, show/hide fields, UI initialization |
| **O**nChange | onChange | Field value changes | Dynamic field behavior, cross-field validation |
| **C**lick | onSubmit | User clicks Save | Final validation before form submits |
| **S**ave | onCellEdit | List cell edits | Inline list editing validation |

**Remember:** **LOCS** = Load, OnChange, Click (Submit), CellEdit (Save).

---

### UI Policy vs Data Policy vs Client Script
| Mnemonic | What | Where It Runs | Scope |
|----------|------|---------------|-------|
| **U**I | UI Policy | Browser (form load/change) | UI behavior only — mandatory, read-only, visible |
| **D**ata | Data Policy | Server (every save path) | Data integrity — form, API, import, all writes |
| **C**lient | Client Script | Browser only | UX feedback — can be bypassed by API/import saves |

**Remember:** **U**→UI (looks), **D**→Data (truth), **C**→Client (feel). Never rely on Client Script for security.

---

### IRE — Identification Before Reconciliation
**Mnemonic:** **I before R**

1. **I**dentification = "Does this CI already exist?" → match existing CI or create new
2. **R**econciliation = "Whose data wins for each field?" → update attributes on matched CI

**Remember:** You can't reconcile what you haven't identified first. Identification runs first; reconciliation only runs on matched CIs.

---

### Update Set Conflicts — ARM
| Mnemonic | Option | What It Does | When to Use |
|----------|--------|--------------|-------------|
| **A**ccept | Accept Remote | Update Set version overwrites target | Update Set version is newer/correct |
| **S**kip | Skip remote update | Keep target instance's version | Target has a fix that must be preserved |
| **M**erge | Merge | Review both versions, combine manually | Both versions have valid changes |

**Remember:** **ARM** = Accept Remote, Skip remote, Merge. For script conflicts (Business Rules, Script Includes), always choose **Merge**.

---

### CMDB — Retire Before Delete
**Mnemonic:** **R before D**

- **R**etire: Set `install_status = retired` — keeps `cmdb_rel_ci` relationships intact for historical impact analysis
- **D**elete: Hard delete — breaks `cmdb_rel_ci` parent/child references, orphaned incidents

**Remember:** Always retire, never delete.

---

### Order vs Priority — Lower = First
| Feature | Ordering Field | Lower Number = |
|---------|---------------|----------------|
| Business Rule | `Order` | Runs first |
| UI Policy | `Order` | Runs first |
| Decision Table | `Order` | Runs first |
| Scheduled Job | `Priority` | Runs first |
| Identification Rule entry | `Priority` | Runs first |
| Reconciliation Rule | `Priority` | Runs first |

**Remember:** **Lower number = runs first**, regardless of whether the field is called `Order` or `Priority`.

---

### Transform Script — Coalesce = Match
| Mnemonic | Setting | Result |
|----------|---------|--------|
| **C**oalesce | `coalesce = true` | Update existing CI (match on key fields) |
| **N**o coalesce | `coalesce = false` | Insert new CI (create duplicate) |

**Remember:** **Coalesce** = "come together" = match existing records instead of duplicating.

---

### Debugging — Log First, Then Debug
| Context | Primary Tool | Command |
|---------|-------------|---------|
| **S**erver | System Log (`sys_log`) | `gs.print()`, `gs.error()`, `gs.info()` |
| **C**lient | Browser Console (F12) | `console.log()`, `debugger;` |
| **B**oth | Script Debugger | Breakpoints, step-through, variable inspection |

**Remember:** **Log first** — `gs.print()` for server, `console.log()` for client. `console.log()` does NOT work in server-side business rules.

---

</details>

---

## Related Guides

- [ITSM guide](../../itsm/itsm-guide/)
- [CSM guide](../../csm/csm-guide/)
- [FSM guide](../../fsm/fsm-guide/)

---

## Further learning:

Capabilities this guide does not cover in depth. Bullet points first; the deep dives are added below as they are researched.

- **App Engine Studio (AES)** — low-code authoring for scoped apps: data, logic, UI, and roles in one place.
- **App Engine Management Center (AEMC)** — governance for citizen development: who can build, what gets promoted, and pipeline visibility.
- **Source control + pipelines** — link an app to Git and use App Engine Pipelines for dev→test→prod promotion; without this, custom apps become unmergeable snowflakes.
- **Delegated development** — scoped roles let non-admins build safely; the guardrail that makes AES governance real.
- **UI Builder / Next Experience** — the workspace authoring surface for custom app pages.
- **Flow Designer and Integration Hub** — the automation layer custom apps use instead of business-rule spaghetti.
- **Application scope and cross-scope access** — plan scope boundaries before building; retro-fitting scope is the most expensive custom-app mistake.
- **App customisation vs configuration** — record which parts are OOTB-modified, or upgrades will silently revert behaviour.

- **Verify in your instance**: most items above are plugin-gated (e.g. `com.snc.`) or release-specific; check *All › System Applications › All Available Applications* before relying on one.
