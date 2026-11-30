# ITOM — IT Operations Management

**Agent:** opencode  
**Date:** 2026-11-10  
**Module:** ITOM (IT Operations Management)  
**App:** IT Operations Management  
**Confidence:** high

---

## Contents

- [Purpose](#purpose)
- [Where to Find It](#where-to-find-it)
- [ITOM Three Pillars Framework](#itom-three-pillars-framework)
- [Official Exam Alignment — CIS-Discovery & CIS-Event Management](#official-exam-alignment--cis-discovery--cis-event-management)
  - [CIS-Discovery (KB0011545)](#cis-discovery-kb0011545)
  - [CIS-Event Management (KB0011604)](#cis-event-management-kb0011604)
- [Discovery PCIE Phase Diagram](#discovery-pcie-phase-diagram)
- [Event Management → Incident Flow Diagram](#event-management--incident-flow-diagram)
- [Out-of-Box Values & Dropdowns](#out-of-box-values--dropdowns)
  - [Event Severity (em_event.severity / em_alert.severity)](#event-severity-em_eventseverity--em_alertseverity)
  - [Alert State (em_alert.state)](#alert-state-em_alertstate)
  - [Discovery PCIE Phases](#discovery-pcie-phases)
  - [MID Server Status (ecc_agent.status)](#mid-server-status-ecc_agentstatus)
- [Re-usable Code / Metadata](#re-usable-code--metadata)
  - [Scoped Application](#scoped-application)
  - [Re-usable Metadata Inventory](#re-usable-metadata-inventory)
  - [Re-usable Code Snippets](#re-usable-code-snippets)
- [Out-of-Box Features](#out-of-box-features)
- [Key Table Hierarchy](#key-table-hierarchy)
  - [Table Relationships](#table-relationships)
- [Integrations](#integrations)
- [Key Fields](#key-fields)
- [Common Mistakes](#common-mistakes)
- [Deep Dive: Event Management → Incident](#deep-dive-event-management--incident)
  - [The flow](#the-flow)
  - [Severity mapping](#severity-mapping)
- [Lab: Create an Event and Watch It Become an Incident](#lab-create-an-event-and-watch-it-become-an-incident)
- [Lab: End-to-End ITOM — Discover → CMDB → Service Map → Cloud → Governance](#lab-end-to-end-itom--discover--cmdb--service-map--cloud--governance)
- [Goals, Benefits & Key Metrics](#goals-benefits--key-metrics)
- [Core Concept Diagrams](#core-concept-diagrams)
- [SLAs, Dashboards & Workspaces](#slas-dashboards--workspaces)
  - [SLA Support](#sla-support)
  - [Out-of-Box Dashboards](#out-of-box-dashboards)
  - [Out-of-Box Workspaces](#out-of-box-workspaces)
- [AIOps Capabilities Deep-Dive](#aiops-capabilities-deep-dive)
  - [Event Correlation & Noise Reduction](#event-correlation--noise-reduction)
  - [Health Log Analysis (HLA)](#health-log-analysis-hla)
  - [Agent Client Collector](#agent-client-collector)
  - [Now Assist for ITOM](#now-assist-for-itom)
  - [Metric Intelligence & Anomaly Detection](#metric-intelligence--anomaly-detection)
  - [Service Observability & Reliability](#service-observability--reliability)
- [ITOM Optimization / Cloud Accelerate](#itom-optimization--cloud-accelerate)
  - [Cloud Services Catalog](#cloud-services-catalog)
  - [Cloud Governance](#cloud-governance)
  - [Cloud Cost Management](#cloud-cost-management)
- [End-to-End ITOM Design (Real-World)](#end-to-end-itom-design-real-world)
  - [The layered stack](#the-layered-stack)
  - [Reference topology](#reference-topology)
  - [MID Server placement — network zones, not subnets](#mid-server-placement--network-zones-not-subnets)
- [MID Server Configuration & Tuning](#mid-server-configuration--tuning)
  - [Parameters that actually exist — and the ones study guides invent](#parameters-that-actually-exist--and-the-ones-study-guides-invent)
- [MID Server Load Balancing — Setup, Capacity Math, and Validation](#mid-server-load-balancing--setup-capacity-math-and-validation)
- [MID Server Versions & Instance Upgrades](#mid-server-versions--instance-upgrades)
- [Discovery Debugging — Every Potential Problem](#discovery-debugging--every-potential-problem)
- [Cloud Discovery](#cloud-discovery)
- [Mac (macOS) Discovery — Is It Supported?](#mac-macos-discovery--is-it-supported)
- [CMDB Relationships — How CIs Connect](#cmdb-relationships--how-cis-connect)
- [CMDB Class Gaps — Store Apps to Consider](#cmdb-class-gaps--store-apps-to-consider)
- [Upgrade Strategy & Instance Strategy](#upgrade-strategy--instance-strategy)
- [Integration & Credential Hygiene](#integration--credential-hygiene)
- [Quiz](#quiz)
- [💡 Memory Aids & Mnemonics](#-memory-aids--mnemonics)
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
- [Official Learning Resources](#official-learning-resources)
  - [Now Learning (Structured Training)](#now-learning-structured-training)
  - [Product Documentation (Technical Reference)](#product-documentation-technical-reference)
  - [Official Videos & Playlists](#official-videos--playlists)

- [Further learning:](#further-learning)

---

## Purpose

IT Operations Management (ITOM) is the set of ServiceNow applications that help IT monitor, discover, and manage infrastructure and services. It includes Discovery, Event Management, Service Mapping, Orchestration, and Cloud Management. ITOM's goal is proactive operations — detecting issues before users report them, and automating routine infrastructure tasks.

ITOM sits on top of the CMDB. Discovery populates CIs; Event Management consumes alerts from monitoring tools; Service Mapping connects CIs to business services; Orchestration automates remediation.

---

## Where to Find It

| Breadcrumb | Path |
|------------|------|
| Module entry | All > IT Operations Management > ... |
| Discovery | All > Discovery > Discovery Schedules |
| Event Management | All > Event Management > Events > All |
| Alerts | All > Event Management > Alerts > All |
| Orchestration | All > Orchestration > ... |
| Service Mapping | All > Service Mapping > ... |
| MID Servers | All > MID Server > MID Servers |

**Tip:** ITOM requires Discovery (`com.snc.discovery.core`) and Event Management (`com.snc.em`) plugins, plus ITOM licensing. Verify both before building ITOM workflows.

---

## ITOM Three Pillars Framework

ServiceNow IT Operations Management (ITOM) is built around three core pillars — **ITOM Visibility**, **ITOM AIOps (Health)**, and **ITOM Optimization / Cloud Accelerate** — all connected through the ServiceNow CMDB.

```mermaid
graph TD
    subgraph "CMDB  -  Single Source of Truth"
        CMDB[cmdb_ci less br or  more cmdb_rel_ci less br or  more alm_asset]
    end

    subgraph "Pillar 1: ITOM Visibility"
        V1[Discovery less br or  more MID Server less br or  more Patterns  and  Schedules]
        V2[Service Mapping less br or  more Application Services less br or  more Top-Down Mapping]
        V3[Certificate  and  less br or  more Firewall Audits]
        V4[Service Graph less br or  more Connectors]
    end

    subgraph "Pillar 2: ITOM AIOps (Health)"
        H1[Event Management less br or  more Alert Correlation less br or  more CI Binding]
        H2[Metric Intelligence less br or  more  and  Health Log Analysis]
        H3[Agent Client less br or  more Collector]
        H4[Service Observability less br or  more  and  Reliability]
        H5[Now Assist less br or  more for ITOM]
    end

    subgraph "Pillar 3: ITOM Optimization / Cloud Accelerate"
        O1[Cloud Services less br or  more Catalog]
        O2[Cloud less br or  more Governance]
        O3[Cloud Cost less br or  more Management]
    end

    V1 --> CMDB
    V2 --> CMDB
    V3 --> CMDB
    V4 --> CMDB

    CMDB --> H1
    CMDB --> H2
    CMDB --> H3
    CMDB --> H4
    CMDB --> H5

    CMDB --> O1
    CMDB --> O2
    CMDB --> O3

    style CMDB fill:#f9f,stroke:#333,stroke-width:3px
    style V1 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style V2 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style V3 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style V4 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style H1 fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style H2 fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style H3 fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style H4 fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style H5 fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style O1 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style O2 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style O3 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

### Pillar 1: ITOM Visibility
**Finds infrastructure and maps service dependencies across on-premises and cloud environments** using tools like Discovery and Service Mapping to populate the CMDB and support impact and root-cause analysis.

| Capability | Purpose | Key Tables | Breadcrumbs |
|------------|---------|------------|-------------|
| **Discovery** | Auto-discovers servers, network devices, applications; populates CMDB | `cmdb_ci`, `discovery_schedule`, `ecc_agent` | All > Discovery > Discovery Schedules |
| **Service Mapping** | Pattern-based top-down mapping of CIs to business services | `cmdb_ci_service`, `cmdb_rel_ci` | All > Service Mapping > Application Services |
| **Certificate & Firewall Audits** | Discovers SSL certificates, firewall rules, network policies | `cmdb_ci_certificate`, `cmdb_ci_firewall` | All > Discovery > Certificate Audits |
| **Service Graph Connectors** | Syncs CMDB with external sources (AWS, Azure, GCP, SCCM, etc.) | `cmdb_ci`, `sys_import_set` | All > Service Graph > Connectors |

### Pillar 2: ITOM AIOps (Health)
**Monitors infrastructure and service health in real time, reduces alert noise, detects anomalies, and automates remediation** using capabilities such as Event Management, Health Log Analysis, Agent Client Collector, and Now Assist.

| Capability | Purpose | Key Tables | Breadcrumbs |
|------------|---------|------------|-------------|
| **Event Management** | Ingests events from monitoring tools, creates alerts, correlates | `em_event`, `em_alert`, `em_correlation_rule` | All > Event Management > Events > All |
| **Metric Intelligence & HLA** | Anomaly detection on time-series metrics; log pattern analysis | `em_metric`, `em_metric_type`, `em_log` | All > Event Management > Metric Intelligence |
| **Agent Client Collector** | Lightweight agent for endpoint telemetry (CPU, memory, disk, processes) | `cmdb_ci_computer`, `em_metric` | All > Agent Client Collector > ... |
| **Service Observability & Reliability** | SLO/SLI tracking, error budgets, service health scores | `em_slo`, `em_sli`, `cmdb_ci_service` | All > Service Observability > ... |
| **Now Assist for ITOM** | GenAI-powered alert summarization, remediation suggestions | `em_alert`, `incident` | All > Now Assist > ITOM |

### Pillar 3: ITOM Optimization / Cloud Accelerate
**Standardizes multi-cloud provisioning, governance, and cost/resource efficiency** through self-service catalogs, policy-controlled workflows, and cloud configuration management.

| Capability | Purpose | Key Tables | Breadcrumbs |
|------------|---------|------------|-------------|
| **Cloud Services Catalog** | Self-service provisioning of cloud resources (VMs, databases, storage) | `sc_cat_item`, `cloud_api_instance` | All > Cloud Management > Cloud Services Catalog |
| **Cloud Governance** | Policy-as-code for cloud resources (tagging, sizing, compliance) | `cloud_policy`, `cloud_resource` | All > Cloud Management > Cloud Governance |
| **Cloud Cost Management** | Cost allocation, anomaly detection, optimization recommendations | `cloud_cost`, `cloud_budget` | All > Cloud Management > Cloud Cost Management |

---

## Official Exam Alignment — CIS-Discovery & CIS-Event Management

This guide maps to two official exam blueprints:

### CIS-Discovery (KB0011545)

| Guide Section | CIS-DISCO Domain | Exam Weight | What's Covered |
|---------------|-----------------|-------------|----------------|
| **Discovery Configuration** | Domain 2: Discovery Configuration — Discovery Setup, Process Flow, Troubleshooting | 35% | Behaviors, clusters, IP services, schedules, PCIE phases, ECC Queue, credentials |
| **CMDB** | Domain 3: Configuration Management Database — CI Class Manager, Identification & Reconciliation | 15% | CI identifiers, reconciliation definitions, data source precedence, de-duplication |
| **Discovery Pattern Design** | Domain 1: Discovery Pattern Design | 35% | Pattern Designer, operations, application identification and connection sections |

### CIS-Event Management (KB0011604)

| Guide Section | CIS-EM Domain | Exam Weight | What's Covered |
|---------------|----------------|-------------|----------------|
| **Event Management → Incident** | Domain 3: Event Configuration and Use — Event setup, process flow, CI binding | 27% | Event rules, thresholds, CI binding, alert management rules |
| **Alerts and Tasks** | Domain 4: Alerts and Tasks — Alert process flow, correlation rules, alert intelligence | 30% | Alert grouping, correlation, priority scores, incident creation |

**Official preparation courses (CIS-Discovery):**
- ServiceNow Fundamentals
- ServiceNow Get Started with Now Create
- ServiceNow Platform Implementation
- CMDB Fundamentals
- Discovery Fundamentals
- CIS-Discovery: Certification Test Prep

**Official preparation courses (CIS-EM):**
- Welcome to ServiceNow
- ServiceNow Administration Fundamentals
- Event Management Fundamentals
- ITOM Overview

**Exam guidance:** Questions are based on official ServiceNow training materials, the ServiceNow Product documentation site, and the ServiceNow developer site.

---

## Discovery PCIE Phase Diagram

```mermaid
flowchart LR
    A[Probe] --> B[Classifier]
    B --> C[Identifier]
    C --> D[Explorer]
    D --> E[Processor or Sensor]
    E --> F[CMDB Updated]
    
    A -->|IP Address| A
    B -->|OS Type| B
    C -->|Serial Number| C
    D -->|Details| D
    E -->|CI Data| E
    
    style A fill:#e58a8a,color:#fff
    style B fill:#e5b567,color:#000
    style C fill:#e5b567,color:#000
    style D fill:#e5b567,color:#000
    style E fill:#4cc38a,color:#000
    style F fill:#4cc38a,color:#000
    
    subgraph "PCIE Phases"
    A
    B
    C
    D
    E
    end
```

**Exam focus:** PCIE phases, ECC Queue, Discovery errors, credentials, CI identifiers (35% of CIS-Discovery exam).

---

## Event Management → Incident Flow Diagram

```mermaid
flowchart TD
    A[Monitoring Tool] -->|Event| B[em_event Table]
    B --> C[Event Rule]
    C -->|Match| D[em_alert Table]
    C -->|No Match| E[Discard]
    D --> F[Alert Correlation Rule]
    F -->|Grouped| G[Single Alert]
    G --> H[Alert Management Rule]
    H -->|Create Incident| I[incident Table]
    H -->|Update Existing| J[Link to Existing Incident]
    
    style B fill:#e58a8a,color:#fff
    style D fill:#e5b567,color:#000
    style G fill:#e5b567,color:#000
    style I fill:#4cc38a,color:#000
    style J fill:#4cc38a,color:#000
    
    subgraph "Event Management"
    B
    C
    D
    F
    G
    H
    end
```

**Exam focus:** Event rules, CI binding, alert correlation, alert management rules, incident creation (27% + 30% of CIS-EM exam).

---

## Out-of-Box Values & Dropdowns

ServiceNow ships with predefined event/alert states and Discovery configurations. Verify against your instance.

### Event Severity (em_event.severity / em_alert.severity)

| Value | Label | Incident Priority |
|-------|-------|-------------------|
| `1` | Critical | P1 |
| `2` | Major | P2 |
| `3` | Minor | P3 |
| `4` | Warning | P4 |
| `5` | Clear | Auto-close |

### Alert State (em_alert.state)

| State | When to Use |
|-------|-------------|
| `New` | Alert created, not yet processed |
| `In Progress` | Agent working the alert |
| `Resolved` | Issue resolved |
| `Closed` | Alert closed |

### Discovery PCIE Phases

| Phase | Purpose |
|-------|---------|
| `Probe` | Sends request to target (IP address) |
| `Classifier` | Determines CI type from probe results (OS type) |
| `Identifier` | Checks if CI already exists (serial number) |
| `Explorer` | Gathers detailed CI information |
| `Processor/Sensor` | Parses data and maps to CMDB |

### MID Server Status (ecc_agent.status)

| Status | Meaning |
|--------|---------|
| `Up` | MID Server is running and reachable |
| `Down` | MID Server is not reachable |
| `Warning` | MID Server has issues but is partially functional |

**Exam focus (CIS-Discovery 35%, CIS-EM 27%+30%):** PCIE phases, event severity, alert states, CI binding, ECC Queue.

---

## Re-usable Code / Metadata

### Scoped Application

ITOM spans multiple scoped applications.

| Scope Aspect | Detail |
|--------------|--------|
| Discovery Scope | `com.snc.discovery` |
| Event Management Scope | `com.snc.em` |
| Orchestration Scope | `com.glide.orchestration` |
| Key tables | `em_event`, `em_alert`, `cmdb_ci`, `ecc_agent`, `discovery_schedule`, `em_metric` |
| Roles | `itil`, `admin`, `em_admin`, `discovery_admin` |

### Re-usable Metadata Inventory

| Re-usable piece | What it is | Where it lives (breadcrumb) |
|-----------------|------------|------------------------------|
| **Discovery Schedules** | Recurring or one-time scans of IP ranges | All > Discovery > Discovery Schedules |
| **Discovery Patterns** | Identification logic for devices and applications | All > Discovery > Discovery Definition > Patterns |
| **Event Rules** | Rules that turn raw events into alerts | All > Event Management > Event Rules |
| **Alert Correlation Rules** | Rules that group related alerts into one incident | All > Event Management > Alert Correlation |
| **MID Server** | Agent that runs discovery/orchestration inside your network | All > MID Server > MID Servers |
| **Orchestration Activities** | Prebuilt automation steps (SSH, PowerShell, SQL, etc.) | All > Orchestration > Activities |

### Re-usable Code Snippets

#### Business Rule: Create Incident from High Severity Alert

```javascript
(function rule(current, previous) {
    if (current.operation() == 'insert' && current.severity == '1') { // Critical
        var gr = new GlideRecord('incident');
        gr.short_description = 'Critical alert: ' + current.node;
        gr.description = current.message;
        gr.priority = '1';
        gr.assignment_group = 'NOC';
        gr.cmdb_ci = current.ci;
        gr.insert();
    }
})(current, previous);
```

#### Script Include: Event Severity Helper

```javascript
var EventSeverityHelper = Class.create();
EventSeverityHelper.prototype = Object.extendsObject(AbstractAjaxProcessor, {
    getSeverityLabel: function() {
        var sev = this.getParameter('severity');
        var map = {'1': 'Critical', '2': 'Major', '3': 'Minor', '4': 'Warning', '5': 'Clear'};
        return map[sev] || 'Unknown';
    },
    type: 'EventSeverityHelper'
});
```

---

## Out-of-Box Features

| Feature | Description | Where |
|---------|-------------|-------|
| Discovery | Auto-discover servers, network devices, applications | All > Discovery > Discovery Schedules |
| Event Management | Ingest events from monitoring tools, create alerts | All > Event Management > Events |
| Alert Correlation | Group related alerts into single incidents | All > Event Management > Alert Correlation |
| Service Mapping | Map CIs to business services | All > Service Mapping > Application Services |
| Orchestration | Automate remediation (SSH, PowerShell, SQL, etc.) | All > Orchestration > ... |
| Cloud Management | Discover and manage cloud resources (AWS, Azure, GCP) | All > Cloud Management > ... |
| MID Server | Bridge between ServiceNow cloud and on-prem network | All > MID Server > MID Servers |

---

## Key Table Hierarchy

| Table | Purpose | Key Fields |
|-------|---------|------------|
| `em_event` | Raw events from monitoring tools | `node`, `resource`, `message`, `severity`, `source`, `time_of_event` |
| `em_alert` | Processed alerts (de-duplicated, correlated) | `node`, `resource`, `message`, `severity`, `state`, `ci` |
| `cmdb_ci` | Configuration items discovered by Discovery | `name`, `ip_address`, `os`, `serial_number` |
| `ecc_agent` | MID Server records | `name`, `ip_address`, `status`, `version` |
| `discovery_schedule` | Discovery scan schedules | `name`, `ip_address`, `frequency`, `state` |
| `em_metric` | Metric data for Event Management | `name`, `value`, `threshold`, `state` |

### Table Relationships

```
em_event
    │
    ├──► em_alert (event → alert via event rules)
    │       (one alert can group many events via correlation)
    │
    ├──► cmdb_ci (event's related CI)
    │
    └──► incident (alert → incident via business rule or correlation)

cmdb_ci
    │
    ├──► cmdb_rel_ci (CI relationships for service mapping)
    │
    └──► ecc_agent (MID Server that discovered this CI)
```

---

## Integrations

| Integration | Direction | Purpose | Protocol |
|-------------|-----------|---------|----------|
| Monitoring Tools (SolarWinds, Datadog, Nagios) | Inbound | Send events/alerts to Event Management | REST/SNMP/Email |
| Cloud Providers (AWS, Azure, GCP) | Inbound | Discover cloud resources | REST API |
| CMDB | Bidirectional | Store discovered CIs and relationships | Internal |
| Orchestration Targets | Outbound | Run commands on discovered hosts | SSH/PowerShell/SNMP |
| ServiceNow REST API | Outbound | Call other ServiceNow instances or external APIs | REST |

---

## Key Fields

| Table | Field | Type | Why It Matters |
|-------|-------|------|----------------|
| `em_event` | `node` | String | The device/resource that generated the event |
| `em_event` | `severity` | Choice | 1=Critical, 2=Major, 3=Minor, 4=Warning, 5=Clear |
| `em_event` | `source` | String | The monitoring tool that sent the event |
| `em_alert` | `state` | Choice | New → In Progress → Resolved → Closed |
| `em_alert` | `ci` | Reference | Related CMDB CI for impact analysis |
| `discovery_schedule` | `frequency` | Choice | How often the scan runs |
| `ecc_agent` | `status` | Choice | Up, Down, Warning |

---

## Common Mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| No event rules configured | Events arrive but never become alerts | Create event rules for each monitoring tool |
| No correlation rules | Hundreds of alerts for one outage | Configure alert correlation by node or CI |
| MID Server can't reach network | Discovery returns no CIs | Place a MID Server **cluster** in each network zone (per firewall boundary, not per subnet) |
| One standalone MID per subnet | Many under-used VMs, no HA, config drift across IP ranges | Two or more MIDs per zone in a load-balancing cluster with identical ranges/capabilities |
| Not de-duplicating events | Alert storm during outage | Use event rules with de-duplication (node + resource + type) |
| Discovery without credentials | Incomplete CI data | Configure Discovery credentials per OS/application |
| Alerts never become incidents | NOC never sees the alert | Business rule or correlation rule creates incident from critical alerts |

---

## Deep Dive: Event Management → Incident

### The flow

1. **Monitoring tool** detects an issue (server down, disk full, service stopped)
2. **Event sent to ServiceNow** via REST, SNMP, or email → `em_event`
3. **Event Rule** evaluates the event → creates `em_alert`
4. **Alert Correlation** groups related alerts → one alert represents one issue
5. **Business Rule** or auto-closure → creates `incident`
6. **NOC agent** works the incident → resolves → closes alert

### Severity mapping

| Event Severity | Alert Severity | Incident Priority |
|----------------|----------------|-------------------|
| 1 (Critical) | Critical | P1 |
| 2 (Major) | Major | P2 |
| 3 (Minor) | Minor | P3 |
| 4 (Warning) | Warning | P4 |
| 5 (Clear) | Clear | Auto-close |

---

## Lab: Create an Event and Watch It Become an Incident

**Instance requirement:** Event Management plugin active.

1. **Navigate** to All > Event Management > Events > All
2. **Click New** and fill:
   - Node: `WEB01`
   - Resource: `CPU`
   - Type: `threshold`
   - Message: `CPU usage at 98%`
   - Severity: `1 - Critical`
   - Source: `Test Monitor`
3. **Submit** — the event appears in the list
4. **Verify** an Event Rule processes it → creates an Alert in `em_alert`
5. **Navigate** to All > Event Management > Alerts > All
6. **Verify** the alert exists with severity Critical
7. **Check** if a Business Rule auto-creates an Incident from critical alerts
8. **If not**, manually create an Incident related to the alert's CI

---

## Goals, Benefits & Key Metrics

| Goal | Benefit | Key Metric | Example Target |
|------|---------|------------|----------------|
| Reduce unplanned downtime | Faster detection of infrastructure issues | Mean Time to Detect (MTTD) | < 5 minutes |
| Faster incident resolution | Events auto-create incidents with full context | Mean Time to Resolve (MTTR) | < 30 minutes |
| Proactive problem prevention | Pattern detection before users notice | Incident volume trend | -10% quarter-over-quarter |
| Better infrastructure visibility | All CIs and their health in one view | CMDB coverage % | > 95% |
| Reduce alert noise | Correlation rules suppress duplicate events | Alert volume | -50% after tuning |
| Faster change impact assessment | Know which services a CI supports | Change success rate | > 95% |

---

## Core Concept Diagrams

```mermaid
graph TD
    subgraph "Monitoring Sources"
        A[Servers]
        B[Network Devices]
        C[Cloud Accounts]
        D[Applications]
    end
    subgraph "MID Server"
        E[Probes  and  Sensors]
    end
    subgraph "Event Management"
        F[Events]
        G[Alert Correlation Rules]
        H[Alerts]
    end
    subgraph "Incident Management"
        I[Incidents]
    end

    A --> E
    B --> E
    C --> E
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I

    style A fill:#e1f5e1,color:#000
    style B fill:#e1f5e1,color:#000
    style C fill:#e1f5e1,color:#000
    style D fill:#e1f5e1,color:#000
    style E fill:#fff3e0,color:#000
    style F fill:#e3f2fd,color:#000
    style G fill:#f3e5f5,color:#000
    style H fill:#ffebee,color:#000
    style I fill:#e8eaf6,color:#000
```

**Reading the diagram:** Monitoring sources feed events through the MID Server → Event Management creates alerts → Correlation rules reduce noise → Alerts become incidents for resolution teams.

```mermaid
stateDiagram-v2
    [ star ] --> New
    New --> InProgress: Acknowledged
    InProgress --> Resolved: Fixed
    Resolved --> Closed: Verified
    InProgress --> Escalated: SLA breach
    Escalated --> InProgress: Re-assigned
    Resolved --> Reopened: Issue returns
    Reopened --> InProgress: Work resumes
```

**Event/alert lifecycle states** — tracking an event from detection through resolution and closure.

---

## SLAs, Dashboards & Workspaces

### SLA Support

ITOM alerting and incident handling use ServiceNow SLAs defined on `task_sla`, which tracks SLA records against task-based tables (`incident`, `em_alert`, `task`).

| SLA Area | What It Tracks | Typical Target |
|----------|---------------|----------------|
| Alert acknowledgment | Time from alert creation to `In Progress` state | < 15 minutes |
| Alert resolution | Time from alert creation to `Resolved` state | < 4 hours |
| Incident response | Time from incident creation to first agent action | < 30 minutes |
| Incident resolution | Time from incident creation to `Resolved` state | < 4 hours |

**MTTD (Mean Time to Detect)** — measured from the triggering event in `em_event` until an alert exists in `em_alert`. Typical target: under 5 minutes.

**MTTR (Mean Time to Resolve)** — measured from alert creation until the related incident reaches `Resolved`. Typical target: under 30 minutes for P1/P2, under 4 hours for P3/P4.

Use `task_sla` to:
- Attach SLA definitions to incidents created from critical alerts (`severity = 1`)
- Track breach risk with `stage`, `has_breached`, and `business_duration` fields
- Escalate tasks when an SLA stage approaches its threshold

### Out-of-Box Dashboards

| Dashboard | Purpose | Where to Find It |
|-----------|---------|------------------|
| Cloud Operations Workspace | Unified view of cloud resource health, cost, and alerts across AWS/Azure/GCP | All > Cloud Operations > Cloud Operations Workspace |
| Event Management Dashboard | Alert volume, severity distribution, top nodes, correlation health | All > Event Management > Dashboards > Event Management |
| Cloud Operations Dashboard | Cloud account usage, spend anomalies, resource utilization trends | All > Cloud Management > Dashboards |

**Key metrics surfaced OOTB:** alert count by severity, MTTD, MTTR, top offending CIs, correlation rate, MID Server health, cloud spend variance.

### Out-of-Box Workspaces

| Workspace | Purpose | Path |
|-----------|---------|------|
| Cloud Operations Workspace | Monitor cloud resources, costs, and alerts in one console | All > Cloud Operations > Cloud Operations Workspace |
| IT Operations Management Workspace | Central entry point for Discovery, Event Management, Service Mapping, Orchestration, MID Server | All > IT Operations Management > IT Operations Management Workspace |

**Workflow tip:** Start in the ITOM Workspace to launch Discovery schedules or Event Management rules, then switch to the Cloud Operations Workspace for cloud-specific health and cost monitoring.

---

## AIOps Capabilities Deep-Dive

### Event Correlation & Noise Reduction

| Feature | Description | Configuration |
|---------|-------------|---------------|
| **Alert Correlation Rules** | Group related alerts by time, node, CI, or custom logic | All > Event Management > Alert Correlation |
| **Temporal Correlation** | Group alerts occurring within a time window | Correlation Rule > Temporal tab |
| **Topological Correlation** | Group alerts based on CMDB relationships (parent/child CIs) | Correlation Rule > Topological tab |
| **Custom Correlation** | Script-based grouping using `CorrelationRuleScriptable` | Correlation Rule > Advanced tab |

**Key metrics:** Correlation rate (% of alerts grouped), noise reduction ratio, MTTD improvement.

### Health Log Analysis (HLA)

| Capability | Purpose | Where |
|------------|---------|-------|
| **Log Ingestion** | Collect logs from MID Server, Agent Client Collector, or syslog | All > Event Management > Log Ingestion |
| **Pattern Detection** | Identify recurring error patterns, anomalies | All > Event Management > Health Log Analysis > Patterns |
| **Log-to-Alert** | Convert log patterns to `em_event` → `em_alert` | HLA Pattern > Create Alert action |
| **Baseline Learning** | Learn normal log patterns over time | HLA > Baseline Configuration |

### Agent Client Collector

| Component | Purpose | Configuration |
|-----------|---------|---------------|
| **Agent** | Lightweight endpoint agent (Windows/Linux/Mac) | All > Agent Client Collector > Agent Download |
| **Collector** | Receives telemetry, forwards to Event Management | MID Server with Agent Client Collector capability |
| **Metrics Collected** | CPU, memory, disk, network, processes, services | Agent Configuration > Metric Selection |
| **Health Scores** | Per-device health score based on metric thresholds | All > Agent Client Collector > Health Scores |

### Now Assist for ITOM

| Feature | Description | Availability |
|---------|-------------|--------------|
| **Alert Summarization** | GenAI summarizes alert details for NOC agents | Now Assist for ITOM plugin |
| **Remediation Suggestions** | AI suggests runbooks, KB articles, or Orchestration flows | Now Assist for ITOM plugin |
| **Incident Auto-Classification** | Categorizes incidents from alerts automatically | Now Assist for ITOM plugin |
| **Root Cause Analysis Assist** | AI correlates alerts, changes, and CMDB for probable cause | Now Assist for ITOM plugin |

### Metric Intelligence & Anomaly Detection

| Capability | Purpose | Configuration |
|------------|---------|---------------|
| **Metric Types** | Define metrics to collect (CPU, memory, custom) | All > Event Management > Metric Types |
| **Thresholds** | Static or dynamic thresholds per metric | Metric Type > Thresholds tab |
| **Anomaly Detection** | ML-based anomaly detection on time-series data | All > Event Management > Metric Intelligence > Anomaly Detection |
| **Seasonal Baselines** | Learn daily/weekly patterns for smarter alerting | Metric Intelligence > Baseline Learning |

### Service Observability & Reliability

| Capability | Purpose | Where |
|------------|---------|-------|
| **SLO/SLI Definition** | Define Service Level Objectives and Indicators | All > Service Observability > SLOs |
| **Error Budgets** | Track error budget consumption per service | All > Service Observability > Error Budgets |
| **Service Health Scores** | Composite health score from metrics, alerts, SLOs | All > Service Observability > Service Health |
| **Reliability Dashboards** | SLO compliance, error budget burn rate, incident impact | All > Service Observability > Dashboards |

---

## ITOM Optimization / Cloud Accelerate

### Cloud Services Catalog

| Feature | Description | Where |
|---------|-------------|-------|
| **Self-Service Catalog** | Order cloud resources (VMs, DBs, storage) via Service Catalog | All > Cloud Management > Cloud Services Catalog |
| **Blueprint Designer** | Drag-and-drop cloud architecture templates | All > Cloud Management > Blueprints |
| **Policy Enforcement** | Apply governance policies at provisioning time | Blueprint > Policies tab |
| **Multi-Cloud Support** | AWS, Azure, GCP, VMware, OpenStack | All > Cloud Management > Cloud Providers |

### Cloud Governance

| Capability | Purpose | Where |
|------------|---------|-------|
| **Policy-as-Code** | Define tagging, sizing, encryption, compliance policies | All > Cloud Management > Cloud Governance > Policies |
| **Compliance Scanning** | Continuous scan of cloud resources against policies | Cloud Governance > Compliance Results |
| **Remediation** | Auto-remediate or create tasks for policy violations | Policy > Remediation Action |
| **Guardrails** | Prevent non-compliant deployments at request time | Cloud Services Catalog > Guardrails |

### Cloud Cost Management

| Capability | Purpose | Where |
|------------|---------|-------|
| **Cost Allocation** | Attribute cloud spend to business units, projects, apps | All > Cloud Management > Cloud Cost Management > Allocation |
| **Anomaly Detection** | Detect unusual spend spikes | Cloud Cost Management > Anomalies |
| **Optimization Recommendations** | Rightsizing, reserved instances, idle resources | Cloud Cost Management > Recommendations |
| **Budget Tracking** | Set budgets, track burn rate, alert on thresholds | Cloud Cost Management > Budgets |

---

## End-to-End ITOM Design (Real-World)

This section is the architecture view: how a production ITOM stack actually fits together, and the design choices that separate a working deployment from a fragile one.

### The layered stack

| Layer | Component | Purpose |
|-------|-----------|---------|
| Discovery | MID Server, Patterns, Schedules, Probes/Sensors, ECC Queue | Find CIs and relationships across on-prem, cloud, mainframe |
| CMDB | CI classes, Relationships, Health, Data Policies | Single source of truth for configuration items |
| Service Mapping | Patterns, Application Services, Business Services | Map CIs to business services for impact analysis |
| Event Management | Event Rules, Noise Reduction, Alert Correlation, AIOps | Turn raw monitoring events into actionable alerts |
| ITOM Health | Health Rules, Dashboards, KPIs | Measure completeness and discovery coverage |
| MID Server | MID Servers, capabilities, clusters | Executes discovery on target networks |

### Reference topology

- **One MID Server *cluster* per network zone** — place them per routed, firewall-isolated zone (data center core, DMZ, cloud VPC/VNet, restricted PCI segment), not per subnet. Discovery should not cross a firewall to reach targets; a routed subnet inside a zone does not need its own MID Server.
- **One MID Server cluster per cloud region** for cloud discovery.
- **Cluster "like" MID Servers** (groups of 2–4, identical capabilities and IP ranges) and prefer **load-balanced** clusters for Discovery — work is shared continuously, so a lost member's jobs are picked up without a manual step. A *failover* cluster works too, but its members sit mostly idle until needed.
- **Dedicate MID Servers to a single purpose**: keep Discovery and Event Management on separate MID Servers. Service Mapping and Discovery can share a MID Server only if their schedules do not run concurrently.
- **Keep LDAP, export sets, and JDBC data sources off clusters entirely** — ServiceNow's own cluster documentation says these should use dedicated, non-clustered MIDs, because a failover restarts the ECC job from the beginning and can duplicate data.
- **Stagger discovery schedules** — never let every schedule fire at the same time.

Real-world sizing data point: customers running clusters of 4 MID Servers (4 vCPU @ 2 GHz+, 32 GB RAM, 80–100 GB disk, 25–100 threads at ~0.5 GB/thread) have discovered roughly 5,000 servers in under two hours.

### MID Server placement — network zones, not subnets

A very common design mistake is reading the platform's *IP range* selection mechanism as an instruction to deploy **one MID Server per individual subnet**. It is not. ServiceNow's guidance is a cluster per **network zone / security boundary**, with **at least two members** per zone.

#### What "1 MID Server per subnet" gets wrong

| Architectural dimension | 1 MID per subnet | ServiceNow best practice | Impact of the subnet model |
|---|---|---|---|
| **Network placement** | One host in every subnet | One cluster per isolated network zone (data center, DMZ, cloud VPC, firewalled segment), placed close to targets | **Over-provisioned.** If internal subnets can route to a shared zone, per-subnet MIDs are infrastructure with no discovery benefit |
| **High availability** | Single node per subnet — a 100% single point of failure | At least 2 MIDs per zone in a load-balancing cluster | **High risk.** Patching, an upgrade, or a host crash stops all ServiceNow activity in that subnet; if every member of a cluster is down, the discovery is cancelled |
| **Workload separation** | One MID carries Discovery, integrations, and events for its subnet | Separate clusters by workload (dedicated Discovery vs Integration/Event) | **Contention.** A heavy scan starves time-sensitive integrations or trap/event traffic on a shared agent |
| **Host and resource sizing** | Many small, under-utilised VMs in quiet subnets | One MID per dedicated host, tuned past OOTB defaults (raise `threads.max` above 25, JVM heap to 2–4 GB) | **Operational overhead.** Dozens of individual VMs means dozens of OS patch cycles, monitoring targets, and upgrade windows |
| **IP ranges, capabilities, applications** | Manually or auto-assigned, mapped 1:1 to each subnet | **Identical** Supported Applications, IP Ranges, and Capabilities on every member of a cluster | **Configuration drift.** Unique range/capability rules on many single servers is the most common source of "work went to the wrong MID" tickets |

#### The recommended architecture

1. **Group subnets by security zone.** Identify which subnets share firewall rules and routing — standard internal LAN/VLANs, a restricted DMZ, an AWS/Azure VPC.
2. **Deploy a cluster of 2+ per zone.** Minimum two members on separate hosts (or separate availability zones). Configure **identical IP ranges, capabilities, and supported applications** on each member — that is the documented prerequisite for a cluster, and it is what lets the platform hand any job to any member.
3. **Split heavy workloads.** In busy zones, run separate clusters for Discovery/Service Mapping and for Integrations/Event Management so a scheduled scan never blocks real-time API or alert traffic.
4. **Reserve a standalone MID for exceptions only.** An air-gapped or strictly firewalled subnet that cannot route to a zone cluster gets its own MID Server — and if the assets there are business-critical, pair it with a second node anyway.

#### Two configuration rules people trip over

- **A MID Server may belong to only one cluster.** Membership in multiple load-balancing clusters produces Discovery authentication/timeout errors (KB0997595) — the single most common MID cluster misconfiguration.
- **IP range auto-assignment is a *selection* mechanism, not a sizing mandate.** ServiceNow's "MID Server IP range auto-assignment" feature assigns a qualified MID Server to a subnet by that subnet's IP address range — it exists so the platform can route a scan to an agent that can reach the target. One cluster covering a whole zone's ranges satisfies it just as well as one MID per `/24`, and it keeps the range table maintainable.

**Interview framing:** "I don't put a MID in every subnet. I place a load-balanced cluster of two or more per network zone — DMZ, internal, each cloud VPC — with identical capabilities and IP ranges on every member, and separate clusters for Discovery versus integrations so scans never starve real-time traffic. A standalone MID only survives as an exception for genuinely air-gapped segments."

---

## MID Server Configuration & Tuning

The MID Server ships deliberately light. You tune two resources: **threads** and **memory**.

### Threads

| Setting | Where | Default | Tuning |
|---------|-------|---------|--------|
| `threads.max` | `<agent_dir>/config.xml` (or the `threads.max` connection parameter) | 25 | Standard worker pool — the probes. Raise to 50 or 100 for heavy Discovery on a big host; settable up to 200, but a Windows MID spends a PowerShell process per thread, so 50 can already saturate 4 cores. See ServiceNow's *Set MID Server thread use* |
| `threads.interactive.max` | `<agent_dir>/config.xml` | 10 | Interactive pool (system commands, heartbeats). Lightweight — rarely worth changing |
| `threads.expedited.max` | `<agent_dir>/config.xml` | 20 | Expedited pool — priority between standard and interactive. Change only if an app floods it |

### Memory

The MID Server JVM default heap is **1 GB**. Raise it in `wrapper-override.conf` and increase it in step with threads. Keep CPU and memory at roughly **80% of full** when the MID Server is at peak — that is the sweet spot; higher and you risk OOM or throttling.

### Parameters that actually exist — and the ones study guides invent

MID Server **parameters** live on the MID Server record (**MID Server → Servers → [MID] → Configuration Parameters**) or in `config.xml`. They apply **only after the MID Server service restarts**, and they have *lower* precedence than MID Server properties.

| Parameter | Default | Purpose |
|---|---|---|
| `mid.log.level` | `info` | Logging verbosity (`debug`, `info`, `warn`, `error` — case-insensitive). Set `debug` while troubleshooting, then reset to `info`; debug logging fills the disk |
| `mid.ssh.debug` | `false` | SSH debug output for the SNCSSH/J2SSH clients only. For the Maverick client use `mid.log.level = debug,com.maverick=debug` instead |
| `mid.http.idle_connection_monitor.debug` | `false` | Debug logging for the Idle Connection Monitor |
| `mid.cim.debug` | `false` | Debug for CIM/WBEM/SLP (SMI-S) collection |

> **Myth check.** Widely-circulated names — `mid.server.max_concurrent_jobs`, `mid.server.max_threads`, `mid.server.timeout`, `mid.discover.max_concurrent_devices`, `mid.discovery.threads` — do **not** appear in ServiceNow's *MID Server parameters* reference. Concurrency is governed by the three thread pools plus how many schedules/clusters point at the MID; there is no per-MID "maximum concurrent discovery jobs" setting. Confirm any parameter name on the instance before planning capacity around it.

### Placement and identity

- Install the MID Server on a local drive in a folder name with **no spaces** (e.g. `C:\ServiceNow\MID_Server_Agent`).
- In production, install **one MID Server per host**.

**Why one MID Server per host in production**

| Reason | What happens if you co-locate |
|--------|------------------------------|
| **Resource contention** | Two MID Servers on one host share CPU, memory, and disk I/O. Discovery jobs are probe-heavy and bursty; one server's GC pauses or thread spikes starve the other. You get slower scans, timeouts, and intermittent failures that are hard to attribute. |
| **Scheduling collisions** | Discovery schedules fire independently. Two servers on one host can launch heavy jobs at the same moment, doubling I/O and network load on the host exactly when capacity is least available. |
| **Maintenance windows** | Patching or rebooting one MID Server now takes down discovery for all the targets assigned to *both* servers on that host. One-per-host means you can restart or upgrade one MID without affecting the other. |
| **Failure isolation** | If a misbehaving discovery leaks memory or pegs CPU on one MID, a co-located MID suffers collateral damage. One-per-host contains the blast radius to a single MID's target set. |
| **Log clarity** | `agent0.log.0`, `wrapper.txt`, and ECC Queue entries mix when two agents write from the same host. Debugging becomes guesswork about which log line belongs to which MID. |
| **Capacity planning** | The MID Server estimator sizes threads and heap per MID. With one-per-host you know exactly what each box can take. With co-located agents you're guessing at split-half allocations. |

**When the rule relaxes:** A single host can run multiple MID Servers only in non-production (sandbox, dev) where load is light and failure carries no consequence. Even then, give each its own folder, service account, and port range so they do not collide.

### Virtual machines, minimum hardware, network, and OS support

**Can a MID Server run on a VM?**
Yes — explicitly. ServiceNow's system requirements state the MID Server supports Windows Server and Linux "including virtual machines and 64-bit systems." VMs are the standard deployment model in most production environments: you get snapshots, easy cloning, HA through the hypervisor, and clean separation from other workloads. Size the VM like a physical host — one MID Server per VM in production, following the same one-per-host rule.

**Minimum hardware**

| Layer | Minimum specification | Notes |
|-------|----------------------|-------|
| CPU | Quad-core, 2+ GHz | One MID Server at 25 concurrent threads (default) |
| RAM | 8 GB | JVM default heap is 1 GB; raise the heap in `wrapper-override.conf` in step with threads. Production typically runs 16 GB. |
| Disk | 40 GB | Logs (`agent.log.*`) and wrapper files grow over time; monitor disk usage. |
| OS | Windows Server 2012/2016/2019/2022/2025 or supported Linux | 64-bit only; 32-bit MID Servers are no longer supported |
| Java | JRE 17.0.10 minimum; 21.0.7 recommended | Managed via the MID Server installer/upgrader |

Real-world production example: 2 CPUs @ 2.20 GHz, 16 GB RAM, 80 GB disk, Windows Server 2012 R2 x64, JVM heap raised to 4 GB — a common sizing for one active MID Server.

**Minimum network**

| Requirement | Detail |
|-------------|--------|
| To the ServiceNow instance | Reliable outbound HTTPS (443) from the MID Server to the instance hostname |
| To discovery targets | Reachability to target hosts on the scanned protocol ports (WMI 135+, SSH 22, SNMP 161/UDP, vCenter 443, WBEM 5989, LDAP 389) |
| Proxy | Supported — set proxy host/port; the proxy must use Basic Authentication for MID-to-instance traffic |
| ECC Queue | The MID Server polls the instance for work; **inbound** connections from the instance to the MID are not required |

Ping proves only L3 reachability — always test the actual service port from the MID host.

**Windows 11 — strongly advised against, and effectively blocked**

A company **can** force a MID Server onto Windows 11 only with a manual ZIP-file install (the `.msi` installer refuses, reporting "This package required minimum OS version: Windows Server 12 or greater"). It is **strongly advised against**:

- **Not a supported OS.** The supported Windows list is Windows Server 2012/2016/2019/2022/2025. Windows 10 and 11 are desktop/client operating systems and are explicitly unsupported — the docs state "Windows 10 is unsupported," and Windows 11 is not on the supported list at all.
- **It is a server product.** The MID Server is designed to run as an unattended background service 24/7 (discovery, orchestration, Service Mapping). Windows 11's servicing, power management, and update behavior are built for interactive desktop use, not server workloads.
- **No support path.** If a Windows 11 MID Server fails, ServiceNow support will point you to a supported OS first — you lose the ability to open a meaningful MID-related support case.
- **Community-confirmed:** installers fail on Windows 10/11 with the server-version requirement error; even the ZIP workaround is officially unsupported.

**Bottom line:** run production MID Servers on Windows Server (or supported Linux), inside a VM if you like — never on Windows 11. If your standard desktop image is Windows 11, that image is not a MID Server host; provision a Windows Server VM instead.

- Prefer a **Windows MID Server** — it can perform Discovery and Automation on both Windows and Unix, whereas a Linux MID Server can only act on Unix.
- Run under a **dedicated service account**, not SYSTEM or root.

### Capabilities and load balancing

- Give each MID Server **capability tags** (`discovery`, `servicemapping`, `cloud`, `event management`) and point schedules at the matching capability.
- For capacity, deploy multiple MID Servers and let the platform load-balance across them. Load-balanced clusters beat failover clusters for horizontal discovery: work is shared continuously and a lost node's work is naturally picked up.
- Monitor with **MID Server → Dashboard** after every tuning change; watch queue depth, ECC queue backlog, and resource utilisation.

### The MID Server estimator

ServiceNow publishes a MID Server planning checklist spreadsheet. Use it to size the number of MID Servers from target count and interaction frequency. Discovery and Service Mapping are "standard" load; Cloud Provisioning and Governance, Event Management, and ACC need more resources.

---

## MID Server Load Balancing — Setup, Capacity Math, and Validation

This is the operational detail behind "load-balanced clusters beat failover clusters." Here is exactly where it is configured, the arithmetic that decides whether the setup is adequate, and how to prove it on a pilot before committing the full estate.

### 1. How and where to set it up (exact steps)

Load balancing in ServiceNow is delivered through **MID Server clusters**, not through a hardware load balancer in front of the agents. (Discovery is outbound from the MID Server; you are balancing *jobs across agents*, not inbound traffic.)

**Step 1 — Prerequisites**
- All MID Servers that will share load must have **similar hardware and configuration** (same CPU/RAM/threads). A weak node drags the whole cluster.
- All members must carry the **same Supported Applications, IP Ranges, and Capabilities** — ServiceNow's documented prerequisite for a cluster ("Ensure that all MID Servers in the cluster have the same capabilities"). A member with a narrower IP range silently excludes its targets from the pool.
- Each MID Server must be assigned the **capability** the work needs (`discovery`, `servicemapping`, etc.).
- A MID Server may belong to **only one load-balancing cluster**. Putting one MID in multiple load-balancing clusters causes Discovery authentication/timeout errors (ServiceNow KB0997595) — this is the single most common misconfiguration.
- **Do not cluster LDAP, export sets, or JDBC data sources.** The docs direct these to dedicated, non-clustered MIDs: on failover the surviving member restarts the ECC job from the beginning, which can return duplicate rows.

**Two things that are not load balancing.** Capabilities (`discovery`, `servicemapping`) only *select* which MIDs are eligible for a job — they do not distribute work. A hardware/software load balancer in front of the agents does not help either: Discovery traffic is **outbound** from the MID to targets, so there are no inbound connections to balance. Distribution happens through the cluster record and the platform's MID Server Cluster Management business rule.

**Step 2 — Create the cluster**
1. Navigate to **MID Server → Clusters** (table `ecc_agent_cluster`).
2. Click **New**.
3. Name the cluster (e.g., `DC1-Discovery-LB`).
4. Set the cluster **type = Load balancing** (the alternative, *Failover*, uses a fixed order and does **not** share load).
5. Save.

**Step 3 — Add MID Servers as members**
- On each MID Server record (**MID Server → Servers**), set its **Cluster** field to the cluster you created (this populates `cluster_id`).
- Alternatively, use the cluster record's member related list to add MID Servers.
- Validate each MID Server afterwards (status **Up**, version matching the instance).

**Step 4 — Point work at the cluster / capability**
- On each **Discovery Schedule** (**Discovery → Discovery Schedules**), the **MID Server** field accepts the cluster (or multiple MID Servers). With a load-balancing cluster, the platform distributes the ECC jobs across members automatically.
- Use **Discovery behaviors** (`c_DiscoveryBehaviors`) when different network segments must be scanned by different MID Servers — a behavior assigns tasks to specific MID Servers on the same or different IP segments.
- For Service Mapping, assign the cluster/capability the same way.

**Step 5 — Verify**
- **MID Server → Dashboards → MID Server Health**: all members **Up**, **Validated**, same version, and each showing **Pending/Processing jobs**.
- Run a small discovery and confirm the **ECC Queue** jobs are spread across the members (each MID processes a share), not all queued on one.

### 2. The capacity math — how many MID Servers, how many threads

There is no magic formula, but there is a defensible calculation you should run and then confirm empirically.

**A. Establish per-MID throughput from a pilot (do not guess it).**
Run one MID Server against a representative sample and measure:
```
R = targets completed per hour      (from Discovery Status duration + target count)
P = average concurrent probes       (from Statistics (3h) on the MID form)
```
`R` is your throughput per MID Server for that mix of OSes/protocols.

**B. Size the cluster for the window.**
```
Required MID Servers = ceil( TotalTargets / (R × DiscoveryWindowHours) / TargetUtilisation )
```
- **TargetUtilisation** = the fraction of a MID's capacity you are willing to use, e.g. **0.60–0.70**. Never plan to run a cluster at 100% — a burst, a slow subnet, or a node outage has nowhere to go.
- Example: 20,000 targets, `R` = 1,000/hr, window = 8 h → raw need = 20,000 / (1,000 × 8) = 2.5 MIDs. At 0.65 utilisation → 2.5 / 0.65 ≈ **3.8 → 4 MIDs**.

**C. Size threads and memory per MID.**
```
Concurrent probes needed = (TotalTargets / DiscoveryWindowSeconds) × AvgProbesPerTarget
Per-MID threads        = Concurrent probes needed / NumberOfMIDs
```
- `threads.max` (config.xml) caps concurrent probes per MID. Default **25**.
- Frequent/continuous discovery at 25 threads → ServiceNow guidance is to **start at 8 CPU cores** per MID.
- JVM heap: **2–4 GB recommended** (raise in `wrapper-override.conf`); keep RAM and CPU at **≤80%** at peak.

**D. Threshold targets to design against (ServiceNow guidance)**

| Metric | Target | Where to read it |
|--------|--------|------------------|
| CPU | **<90% average, <95% peak** (frequent discovery: <70% avg, <90% peak) — brief 100% spikes are normal | MID Server Health / Performance tab |
| Memory | **<80% of host RAM** and **<80% of max JVM heap** | MID Server Health (`Max memory used %`) |
| ECC Queue depth | **Clears between discovery runs** | MID Server → ECC Queue |
| Discovery duration | Stable trend, not creeping up run-over-run | Discovery → Status |
| Thread activity | No sustained saturation of `threads.max` | Statistics (3 hours) on MID form |

### 3. Reports and dashboards that tell you if the setup is fine

- **MID Server → Dashboards → MID Server Health** — the primary panel. Columns: **Mean CPU used %**, **Max memory used %**, **Pending jobs**, **Processing jobs**, version/validation. The **Performance** tab trends CPU and memory over 30 days; two built-in reports — *Avg Percentage of CPU Used* and *Avg Percentage of Max Memory Used* — quantify drift.
- **MID Server → ECC Queue** — input/output depth and **age**. Look for a rising **ready** count without matching **processing/processed** (a read-side problem), or steady growth that never drains (a capacity bottleneck).
- **Discovery → Status** — per-run duration, errors, warnings; the throughput and quality record.
- **Statistics (3 hours)** related list on the MID Server form — live thread usage.
- **MID Server Resource Threshold Alerts** — enable the system properties; the platform samples every 10 minutes, compares averages to thresholds, writes breaches to `ecc_agent_issue`, and can email/notify. (Default is **disabled** — turn it on or you fly blind.)
- **Application Insights → Overview** — ECC queue graphs (ready/processing/processed) for load-handling and efficiency.

**Go/no-go rule:** the cluster is "fine" when, across several real runs, CPU stays <90% avg / <95% peak, memory <80% of RAM and heap, **the ECC queue clears between runs**, discovery duration is stable, and no member is consistently idle or saturated. If any of these fail, add a MID Server or increase threads/heap — in that order.

### 4. Pilot on a subset first — never run the full batch cold

**Test on a small, representative subset first.** The ServiceNow checklist itself says "test discovery against sample devices." Concretely:

1. **Sample ~20–50 targets** spanning every OS and protocol in the estate (Windows/WMI, Linux/SSH, network/SNMP, cloud, one Mac if present) — not just the easy ones.
2. Run the cluster against that sample and capture `R`, CPU, memory, queue depth, and duration.
3. **Extrapolate** with the formula in §2 and compare to thresholds in §2D.
4. Only if it passes, **scale up in stages** (e.g., 10% → 25% → 50% → 100% of targets), re-checking the dashboard at each stage.

Why not the full batch: a cold full run on an undersized cluster produces timeouts, partial CIs, and an ECC backlog that can take hours to drain — and it is much harder to diagnose than a failed pilot. The pilot is cheap; the failed full run is not.

---

## MID Server Versions & Instance Upgrades

### Yes — MID Servers have their own version

The MID Server ships on a release cycle independent of your ServiceNow instance. You'll see the version on **MID Server → Servers** (table `ecc_agent`) in the **Version** column, next to the **Validated** flag. The instance and the MID Server share much of the same Glide Java code, so a version mismatch can break discovery, orchestration, and Service Mapping — not just cosmetically, but functionally:

- The MID Server may fail to **validate** against the instance.
- Commands sent from the instance to the MID Server may not be processed.
- Data coming back from the MID Server may be rejected.
- Validation and encryption **keychain** APIs may not match.

So version alignment is a real operational concern, not a vanity number.

### Auto-upgrade: the default path

**MID Servers upgrade themselves automatically.** When the instance upgrades and a MID Server no longer matches the instance version, automatic upgrade is triggered:

1. The MID Server downloads the new package from **install.service-now.com**.
2. It replaces the old files in-place.
3. It restarts with the new version.

This happens at the **end of every instance upgrade**. So in the normal case, you do **not** manually patch each MID Server when the instance upgrades — the platform handles it.

**What you must confirm:** auto-upgrade only works if the MID Server can reach `install.service-now.com` (outbound HTTPS 443). Air-gapped or proxy-locked MIDs can't download the package and will stay on the old version after the instance moves ahead.

### Manual patching: when auto-upgrade can't run

If a MID Server can't reach `install.service-now.com`, you upgrade it manually:

1. Download the MID Server package (`mid.zip`) from **install.service-now.com** for the target version.
2. On the MID Server host, stop the MID Server service.
3. Back up `config.xml`, `wrapper-override.conf`, and any custom parameters/scripts.
4. Extract the new package over the existing installation (preserving your config files).
5. Restart the MID Server service.
6. Verify on **MID Server → Servers**: Version matches the instance, **Validated = yes**, status **Up**.

There is also a **manual upgrade via the MID Server record** on the instance for some paths — check **MID Server → Servers → [MID]** for an upgrade option where available.

### Instance upgrade procedure — where MIDs fit

| Phase | Action |
|-------|--------|
| Before instance upgrade | Note current MID Server versions; confirm all MIDs are **Validated** and **Up**. Freeze new MID installs. |
| Instance upgrade | The instance upgrades first. Auto-upgrade triggers for each MID that can reach `install.service-now.com`. |
| After instance upgrade | Verify every MID Server's version matches the new instance version and **Validated = yes**. Investigate any that didn't auto-upgrade (network, proxy, disk space). |
| Remediation | Manually patch any lagging MIDs; re-validate. Do not run discovery against a version-mismatched MID. |

**Don't run production discovery during the version-mismatch window.** Wait until every MID Server reports the matching version and is validated.

### Go/no-go checklist for instance upgrades

- [ ] All MID Servers **Validated** and **Up** before the instance upgrade begins.
- [ ] Auto-upgrade reachable: each MID host can reach `install.service-now.com:443` (or a configured proxy).
- [ ] After the instance upgrade, every MID version matches the instance version.
- [ ] **Validated = yes** on every MID Server record.
- [ ] No discovery schedules running until the above are true.

### Bottom line

- **Yes, MID Servers have versions** — tracked independently of the instance.
- **You do not normally patch them manually** on instance upgrade: auto-upgrade handles it.
- **But you must verify** — auto-upgrade fails silently on air-gapped or proxy-blocked MIDs, leaving a version mismatch that breaks discovery. Treat "every MID validated after upgrade" as a hard gate, not an assumption.

---

## Discovery Debugging — Every Potential Problem

Debug top-down. Do not change two things at once.

### Step 1 — Is the MID Server healthy?

- **MID Server → Servers**: status must be Up, version must match the instance.
- Your branch may have a MID Server on one version that fails discovery while another succeeds on a different version — **run the discovery on a different MID Server** to rule that out first.
- Check the **ECC Queue** (`Discovery > Output and Artifacts > ECC Queue` or `ECC > Queue`). Output records go ready → processing → processed; input records go ready → processing → processed or **error**. ECC processing errors are the primary starting point for a failed discovery.

### Step 2 — Network reachability (run the test FROM the MID Server)

**What this step is — and is not.** You run these checks **on the MID Server host itself** (or on a machine on the same network segment as the MID Server), **pointed at the target endpoint you expect it to discover**. You are proving that *the MID Server can reach that target on that port*. It is a **manual, out-of-band network diagnostic** — nothing gets "entered into ServiceNow," and it does not configure the MID Server. The MID Server's own Shazzam port-scanner does this during discovery; you are doing it by hand first so you can see the result with your own eyes and rule the network in or out before blaming credentials or patterns.

**Where to run each command:**
- If your MID Server runs on **Windows Server** → open PowerShell/RDP on that host and use `Test-NetConnection` (native) or download **psPing**.
- If your MID Server runs on **Linux** → SSH into that host and use `nc -zv` / `telnet` / `nmap`.
- The `<ip>` is the **target** (the machine you want discovered), never the MID Server's own IP.

**A failed test here means discovery will fail for that target regardless of credentials** — fix the network first.

| Protocol | Port(s) | Run on the MID host, toward the target |
|----------|---------|----------------------------------------|
| WMI (Windows) | TCP 135 (+ dynamic RPC range) | Windows: `Test-NetConnection <target-ip> -Port 135` · Linux: `nc -zv <target-ip> 135` |
| SSH (Linux/Unix/Mac) | TCP 22 | `nc -zv <target-ip> 22` or `telnet <target-ip> 22` |
| vCenter | TCP 443 | `nc -zv <vcenter-ip> 443` or `telnet <vcenter-ip> 443` |
| WBEM (ESXi) | TCP 5989 | `nc -zv <esxi-ip> 5989` |
| SNMP | UDP 161 | `snmpwalk -v2c -c <community> <target-ip> .1.3.6.1.2.1.1` (TCP `nc` won't test UDP) |
| LDAP | TCP 389 | `nc -zv <dc-ip> 389` |

**Tool notes:**
- `Test-NetConnection` (PowerShell) tests **TCP** only — it cannot check **SNMP/UDP 161**; use `snmpwalk` for that.
- `telnet` is fine for a quick TCP check but is often not installed; `nc -zv` (netcat) or `nmap -p 22,135,443,5989 <target>` is more reliable and can sweep several ports at once.
- WMI needs more than 135: after the initial handshake Windows picks a **dynamic RPC port** (or the RPC range fixed in `mid.wmi` config). Opening 135 alone with the dynamic range firewalled still breaks WMI — the classic "ping works, discovery fails" case.

**Batch ping (L3 only):** `Test-Connection -ComputerName (Get-Content C:\Data\Computers.txt) -Count 1` proves the host is up — but a successful ping with a blocked port still fails discovery. **Always test the actual service port, not just ping.**

**Then re-run discovery for just that target** (Debug mode on the schedule, single-IP scope) and compare: if the manual port test passes but discovery still fails, the problem is past the network — move to Step 3 (credentials) or Step 6 (patterns). That is exactly how this step earns its place: it splits "network problem" from "everything else."

### Step 3 — Credentials

- Test outside ServiceNow: RDP to a Windows host validates the credential; PowerShell `gwmi win32_operatingsystem -computer <ip> -credential '<domain>\<user>'` validates WMI directly.
- Authentication failures → add the correct credential to **Discovery → Credentials**.
- WMI/impersonation errors → confirm the domain is in the credential, the MID service account has permission, and the firewall allows WMI.
- Special characters in passwords can break XML parsing — escape them correctly.

### Step 4 — MID Server debug logs

1. **MID Server → Servers → [MID] → Configuration Parameters → New**: set `mid.log.level` = `debug`.
2. Reproduce the failure.
3. Set `mid.log.level` back to `info` afterwards (debug logging is heavy).
4. **Grab MID logs** from the MID Server record to pull the bundle.
5. On the host, read `~\agent\logs\agent0.log.0` and `wrapper.txt`; the presence of `agent0.log.0.lck` confirms the MID is running.

Look for: `Connection timed out`, `Authentication failed`, `No WMI connection`, `Pattern execution error`.

### Step 5 — Discovery Status detail

- **Discovery → Status → History**: open the run and read the Errors/Warnings per phase (Shazzam/port scan, Horizontal Discovery, Vertical Discovery).
- Common messages:

| Error | Cause | Fix |
|-------|-------|-----|
| No WMI connection | Ports/firewall/credentials | Test WMI from MID host; open port 135 + RPC range |
| No sensor defined | Sensor missing/disabled | Enable the sensor for the active probe |
| Probe not found | Wrong sys_id / deleted probe | Restore the probe record |
| Payload size exceeded | Large discovery payload | Set `mid.discovery.maxpayloadsize` to a negative value to disable the limit |
| SSH errors | Shell support, script transfer, session validity | Verify SSH shell and file permissions |
| Command timeout | Slow target or wrong command | Check target load and normaliser |

### Step 6 — Patterns

**"Pattern must be Active and must include the target CI class" — what that means, and which phase the class is known in**

Horizontal discovery has four phases: **Scanning → Classification → Identification → Exploration**. Patterns only run in the **last two** — Identification and Exploration. Scanning and Classification still use probes as normal.

Where the CI class is decided:
- **Classification** is where the **CI class is actually determined.** The classification probe returns OS/device detail and *that determines the class of the CI* (e.g. Windows Server vs Linux vs SNMP device). One classification probe runs per discovered device.
- **Identification** — the classifier selects the pattern (via its trigger probes), and the pattern's **identification section** confirms the CI class, applies the identification rule, and decides **insert vs update**. So yes — by Identification the class is effectively known and being applied.
- **Exploration** — the pattern's **exploration section** uses that CI class to collect attributes and related CIs (disks, NICs, software, processes). Each related CI has its own class too.

So: the class is **determined at Classification**, then **used/confirmed in Identification and Exploration**. "Active" means the pattern and its classifier are enabled so the class that Classification produced triggers this pattern; "includes the target CI class" means the pattern's identification section targets the correct CI class and its identification rule is defined for it — in **both** the Identification and Exploration sections.

**What running a pattern in Debug Mode actually does**

Debug Mode executes the pattern against **one target**, step by step, in isolation — no full discovery, no CMDB write. It runs the real commands/probes on the target via a MID Server and returns the **raw output of every step**, including the parsed variables each step produced. It is the only way to see the output of the **final step** of a pattern.

**What it shows**
- Per-step **command output** (the actual SSH/WMI/etc. payload the MID Server ran).
- The **parsed/assigned variables** produced at each step (values set via `Set Parameter Value` operations).
- Each step's **status**: success, or **no match** / empty — i.e. exactly where a parse, regex, or command fails.
- The **input vs output** of the step under test, so you can see the command returned data but the parse didn't extract it.
- With **Run Again (Debug)** on an ECC input record, the **script debugger** attaches for the pattern's pre/post scripts.

**How to debug with it (exact steps)**
1. Go to **Pattern Designer → Discovery Patterns**, search/open the pattern.
2. **Open it from Pattern Designer** by clicking a link in the **Identification** or **Extension/Exploration** section — opening straight from the list view does **not** expose Debug Mode.
3. Click the **Debug Mode** UI action.
4. Enter the debug parameters:
   - **Horizontal (infrastructure) discovery:** just a **PID + IP address** (no entry point).
   - **Top-down (Service Mapping) application patterns:** requires an **Entry Point** (Debug Type = Application; infrastructure patterns are horizontal-only and don't ask).
5. Run the steps (or the whole pattern) and read the output panel — find the first step that returns **empty / no match**.
6. Fix the failing step: correct the command syntax for that OS, the regex/parse, or the credential/protocol mapping. Re-run in Debug Mode until every step returns the expected variable.
7. For **pre/post scripts**: **Discovery log → ECC Queue → select the `input` record → Run Again (Debug)** attaches the execution context to the script debugger.

**Gotchas that waste hours**
- If the host CI **State = Absent**, pattern debugging **will not work** for that host. Restore the CI state first.
- Debug sessions can **time out** on long patterns (known issue KB3143385) — debug the failing section, not the whole pattern.
- Debug Mode needs a **reachable MID Server** with the right capability, same as real discovery — a debuggable pattern still fails if the network/credential is wrong. Debug Mode proves the *pattern logic*, not the *network path* (that was Step 2).

**The point of Debug Mode vs full discovery:** it isolates pattern logic from everything else. If full discovery fails but Debug Mode returns clean output for the same target, the fault is upstream (network/credential/classifier trigger) or downstream (identification rule/coalesce) — not the pattern's parse steps.

### Step 7 — CMDB write, coalesce, and identification rules

Discovery writes need ACL permission on `cmdb_ci` and derived tables. Duplicates almost always trace to the **identification rules** (the modern replacement for the old "coalesce" concept), so this is where to look.

**"Coalesce" today = the Identification and Reconciliation Engine (IRE).**
An **identification rule** applies to a CI class and is built from a **single CI identifier** plus **one or more identifier entries**, each with its **own priority**. IRE tries the entries **in priority order** to decide "is this an existing CI or a new one?" This is what people still call "coalescing."

**What a "normal" coalesce looks like**
Out-of-the-box server classes ship with a sensible precedence, roughly:
- **Priority 10:** Serial number (or UUID)
- **Priority 20:** Name
- **Priority 30:** MAC address

Most-strong-and-stable attribute first, weaker fallbacks after. That precedence — not a single attribute — is the "normal" pattern.

**Multiple attributes: together vs individually (the key distinction)**

| You want… | How to build it | Effect |
|-----------|------------------|--------|
| **All must match** (stricter) | Put multiple criterion attributes in **one identifier entry** | They are **ANDed** — the entry only matches when every listed attribute is present and matches |
| **A fallback chain** ("serial, else name") | Put each attribute in its **own identifier entry**, ordered by **priority** | IRE tries serial first; if serial is **missing**, it falls through to the name entry |

So **serial number + name inside one entry = AND** (both required) — that is *not* a fallback. If you put them in one entry and serial is missing, the entry won't match at all.

**Your example — "serial number, and if missing, a name":**
Yes, this is legitimate and is **best practice**, but you build it as **two identifier entries**, not one:
- Entry 1 (priority 10): criterion = **Serial number**
- Entry 2 (priority 20): criterion = **Name**

IRE tries serial first. If serial is absent from the payload, it uses name. This is exactly what priority-ordered entries are for.

**The gotcha that trips people up:** the fallback fires when the higher-priority attribute is **absent/insufficient**, not simply when it doesn't match. If a serial number **is present** but matches no existing CI, IRE generally **creates a new CI** using that serial rather than falling through to the name entry — which is usually the right outcome (a serial number is authoritative). Design your expectations around "missing → fall through," not "no match → fall through."

**Independent vs dependent identifiers**
- **Independent** — unique on its own (serial number, UUID, MAC). Correct for servers.
- **Dependent** — only unique in combination with a related CI (e.g. a network interface identified by MAC **plus** the server it belongs to). Use for child CIs like NICs, disks.

**Other rules that matter**
- **Inheritance:** a child class inherits the parent's identification rule unless you define its own — check the effective rule, not just the class you're looking at.
- **Reconciliation rules are separate** from identification: identification answers "same CI?", reconciliation answers "which data source wins when two disagree?" Don't conflate them.
- **Audit duplicates** with **CMDB Health → Duplicate CIs** / the IRE dedupe tooling, then fix the rule rather than merging by hand.

**Best-practice summary**
1. Prefer strong, stable, unique attributes — serial number, UUID, MAC — as the top-priority entry.
2. Use **name only as a fallback**, never as the sole identifier (names duplicate and get renamed).
3. One attribute-set per identifier entry; use **priority** to express fallback, **AND** to express "all must match."
4. Use independent identifiers for top-level CIs, dependent for children.
5. Verify the effective (inherited) rule for the class before blaming detection.

- The MID Server issue table (`ecc_agent_issue`) and resource-threshold alerts warn before the MID Server falls over.

---

## Cloud Discovery

**Providers:** AWS, Azure, GCP, Oracle Cloud (OCI), Alibaba Cloud, IBM Cloud — per ServiceNow's *Discovery for cloud environment* page. Continuous/event-driven visibility is limited to AWS, Azure and GCP.

### Configuration path

1. **All > Cloud Provisioning and Governance > Cloud Accounts → New** — create the cloud account (the account is the logical container; service accounts carry the credentials per provider/datacenter). Cloud Discovery without CPG can also be configured from the cloud setup in the Discovery Admin Workspace.
2. Credentials: Access/Secret key (AWS), Service Principal (Azure), Service Account JSON (GCP). Prefer IAM roles / workload identity over long-lived keys.
3. Create a **Cloud Discovery Schedule**, pick regions and resource types (compute, storage, databases, load balancers, VPCs).
4. Assign a MID Server with network reachability to the provider endpoints.

### What cloud discovery finds

Compute instances, storage buckets/volumes, managed databases, load balancers, virtual networks/subnets, and (with tags) resource grouping. It is **read-only** — it never changes cloud resources.

### Cloud-specific failure modes

| Symptom | Cause | Fix |
|---------|-------|-----|
| Empty inventory | Wrong credentials or region | Re-verify principal and selected regions |
| Throttling / partial results | API rate limits (AWS especially) | Scan fewer regions, stagger, request limit increases |
| Access denied | Missing IAM actions (`ec2:DescribeInstances`, `tag:GetResources`, etc.) | Grant the required read actions |
| Private subnet resources missing | MID Server cannot reach route table / API | Place a MID Server in the VPC or use a proxy |
| Security group blocks MID | NACL/SG rules | Allow MID Server egress to provider endpoints |

### Cloud Discovery vs Service Graph Connector (e.g. the AWS SGC)

These are two different tools that both put AWS resources into your CMDB, and people constantly confuse them. They differ in **category, mechanism, depth, and governance**.

| Dimension | Cloud Discovery (pattern-based) | Service Graph Connector for AWS |
|-----------|--------------------------------|--------------------------------|
| Category | **ITOM Discovery** (part of ITOM Visibility) | **CMDB integration** (Service Graph Connector, a Store app) |
| Mechanism | Discovery patterns/probes driven by a **MID Server** calling AWS APIs (Describe calls / SSM) | Connector framework that talks **directly to AWS APIs**; pulls multi-account data |
| MID Server | **Required** (cloud-capable MID Server) | **Not required** — optional only if firewall/proxy policy forces traffic through one |
| Depth | **Deep host-level** visibility (OS/app detail, via SSM etc.); feeds **Service Mapping** and Event Management tie-in | **Broad service + relationship coverage**, CMDB-first; curated mappings to CSDM |
| Relationships | Built via patterns / Service Mapping | Ships curated relationship mappings and identification rules |
| Data source | Discovery data source | SGC data source (processed through **IRE**) |
| Multi-account | Configure per account/schedule | One ServiceNow service account pulls **all AWS accounts** |
| Best for | Operational ITOM: host-level visibility, Service Mapping, dependency views | Governed, scalable **CMDB population** from a cloud-first estate; broad service coverage |

**What each one actually does**
- **Cloud Discovery** is *Discovery*. It scans the cloud account, classifies resources, and runs patterns to record CIs and their attributes — the same engine that discovers your on-prem servers. It is the right choice when you need cloud resources to participate in **Service Mapping, Dependency Views, and Event Management**, or when you need detailed **host-level** data.
- **Service Graph Connector (SGC)** is an *integration*. It pulls authoritative data from AWS and loads it into the CMDB through IRE with predefined mappings and identification rules. It is the ServiceNow-recommended way to ingest **third-party authoritative CMDB data at scale**, and it covers a broad set of AWS services and relationships without a MID Server in the default path.

**Do they overlap — and can you run both?**
Yes, they overlap heavily on compute/network/storage, and running both **without aligned IRE rules will create duplicate CIs and reconciliation fights.** Two sane patterns:
1. **SGC as the CMDB source of truth** for AWS inventory + **Cloud Discovery** only for Service Mapping/operational depth on the hosts you actually map. Align identification rules so both resolve to the same CIs.
2. **Pick one per resource type** — e.g. SGC for the broad AWS service inventory, Cloud Discovery for the specific application hosts in a business service.

**Rule of thumb:** cloud-first CMDB and broad service coverage → **SGC**. Host-level operations, Service Mapping, alert correlation → **Cloud Discovery**. Don't run both blindly against the same resources.

ServiceNow's own "Choose the Right Cloud Discovery Method" training compares Cloud Discovery, Cloud SGCs, Horizontal Discovery, and ACC — worth referencing when you scope an environment.

---

## Mac (macOS) Discovery — Is It Supported?

Short answer: **the MID Server host cannot run on macOS, but a Windows or Linux MID Server can discover Macs as targets.** These are two different things, and mixing them up is the usual source of confusion.

### Two separate questions

| Question | Answer |
|----------|--------|
| Can the **MID Server itself** run on macOS? | **No.** The MID Server host OS is Windows Server or Linux (plus legacy Solaris/HP-UX). macOS is not a supported MID Server host. |
| Can Discovery **find Macs as target computers**? | **Yes.** Mac (OS/X) is a supported discovery target, discovered over **SSH** exactly like a Unix/Linux host. |

So "Windows is preferable" refers only to *where the agent runs*, not to whether Macs can be discovered. A Windows Server MID Server discovers Macs perfectly well.

### How Mac discovery works

- **Protocol:** SSH (port 22). The same SSH credential type used for Unix/Linux.
- **Enable SSH on the target Mac:** System Settings → General → Sharing → **Remote Login** (can be automated via MDM).
- **Credentials:** supply Discover's SSH user; no special privileges are required for the base classification of a Mac.
- **Data collected** (via `uname`, `system_profiler`, `ps`, `lsof`, `ifconfig`):
  OS and version, serial number, CPU type/speed/count, RAM, disk volumes and free space, network adapters (IP, MAC, netmask, DHCP), and running processes.
- **Classification:**
  - Mac **workstations** (MacBook, iMac, Mac mini, Mac Pro) → `cmdb_ci_computer`
  - Mac **servers** (OS X Server) → `cmdb_ci_osx_server`
  - Manufacturer assumed Apple; model/serial from `system_profiler`.

### Caveats

- Macs are **end-user devices**, not servers, for most estates — discovering them via SSH means every Mac must have Remote Login enabled and reachable, which is often blocked by endpoint security or only enabled via MDM.
- For **large Mac fleets**, agent-based collection is usually the better fit: the **Agent Client Collector (ACC)** supports macOS (Catalina, Big Sur, Monterey, Ventura; x86_64 and Apple Silicon). Horizontal SSH discovery is fine for a handful of Mac servers; ACC scales better across hundreds of laptops.
- The MID Server does **not** validate SSH host keys, so for Mac targets (as with any SSH target) prefer **key/certificate authentication** over passwords and limit sensitive data on the connection.

### Bottom line

Keep your MID Servers on Windows Server or Linux. Point them at Macs over SSH to discover them; use ACC for large Mac populations. macOS is a discovery *target*, never a MID Server *host*.

---

## CMDB Relationships — How CIs Connect

### Which method to use

| Method | Use when |
|--------|----------|
| Out-of-box CMDB relationships | Standard CI types (Server→OS, Server→Cluster, Service→Server) |
| CI Relationship Rules | Automate relationship creation from matching CI pairs |
| Service Mapping | Discover real application dependencies from traffic/config |
| Manual relationship | One-off gaps not covered by automation |
| Integration / federation | External CMDB sync |

### Is it common practice to use out-of-box connection types?

**Yes — always start with OOB relationship and connection types.** They are maintained by ServiceNow, understood by OOB reports, health checks, and Dependency Views. Only create custom relationship types when OOB genuinely cannot express the dependency, and document each one in the CMDB governance model. Service Mapping establishes most application-to-infrastructure relationships automatically from discovered traffic and configuration.

### Store apps for relationships

- **CMDB Health** — flags inconsistent or orphaned relationships.
- **Service Mapping** — pattern-based application service discovery.
- **Dependency Views** — visualize upstream/downstream dependencies.

---

## CMDB Class Gaps — Store Apps to Consider

When OOB CI classes do not cover your estate, the ServiceNow Store is the usual answer.

| Gap | Store search term | Typical apps |
|-----|-------------------|--------------|
| Network devices | "network CMDB", "network device" | Network CMDB, enhanced network discovery |
| Mainframe / z/OS | "mainframe", "z/OS" | Mainframe CMDB, z/OS discovery packs |
| Storage arrays / SAN | "storage array", "SAN" | Storage CMDB, SAN discovery |
| Kubernetes | "Kubernetes", "k8s" | Kubernetes Discovery, container CMDB |
| Containers | "container", "Docker" | Container Discovery |
| Multi-cloud | "multi-cloud CMDB", "cloud CMDB" | Cloud CMDB extensions |
| SaaS applications | "SaaS CMDB" | SaaS CMDB, SaaS discovery |

**Evaluate before installing:** ServiceNow certification, active support, pricing model (per-CI vs flat), whether it **extends** OOB classes (preferable) or forks them, and whether it feeds existing CMDB Health and Relationship Rules.

---

## Upgrade Strategy & Instance Strategy

### When should you upgrade?

- You need CI classes or features only in newer releases (CSDM updates, new ITOM capabilities).
- Security vulnerabilities are patched in a newer release.
- Performance problems are fixed upstream.
- Your release is leaving the supported window.

"Being on the latest" is not a goal by itself — it is a goal **only after your own regression passes**. Stay within roughly one major release of current if you want predictable upgrades, and plan at least one upgrade per year.

### Upgrade order — always Dev first

1. **Dev instance** — upgrade first; run regression against every customization, integration, script and flow.
2. **Test / QA / UAT** — upgrade next; test with realistic data volume and business acceptance.
3. **Production** — upgrade last, in a maintenance window, with a rollback plan.

### Clone order ties into upgrades

- Always move customizations **up the stack** (Dev → Test → Prod). Customizations introduced mid-stack get overwritten by the next push from Dev.
- Before a clone, freeze Dev work and preserve sub-production data you do not want overwritten.
- Typical production clone: clone Prod down to a sub-production instance with Dev as the target, then rebuild sub-prod data.
- After any clone, re-check MID Server credentials — the platform flags post-clone MID credential issues automatically.

### How many instances should a customer have at minimum?

| Instance | Purpose | Minimum |
|----------|---------|---------|
| Dev | Development, integration testing | 1 |
| Test / QA / UAT | Testing and business acceptance | 1 |
| Prod | Production | 1 |
| **Minimum total** | | **3** |

More instances (e.g. adding a separate Sandbox for training) mean more maintenance, more upgrade work, and more clone coordination — so a 3-instance Dev/Test/Prod model is the common minimum, and 4 (adding UAT or Sandbox) is common in larger organisations.

---

## Integration & Credential Hygiene

- Create a **dedicated integration user** with least-privilege roles — never use a personal admin account.
- Store OAuth client secrets and API keys in **encrypted storage** (ServiceNow encrypted fields, cloud secret managers, environment variables), never in a repo, ticket or chat.
- Rotate credentials on a schedule and revoke the old ones.
- Inventory every external credential (Salesforce OAuth, AWS keys, Azure principal, GCP service account) with its storage location and purpose, so rotation and offboarding are deliberate rather than accidental.

---


## Lab: End-to-End ITOM — Discover → CMDB → Service Map → Cloud → Governance

This is the capstone lab for the module: prove the whole chain, not one widget. Budget 3–4 hours on a sub-production instance; every step has an observable artifact you can screenshot for an interview portfolio.

**Prerequisites:** a validated MID Server (or cluster) with network reach to at least one target; Discovery (`com.snc.discovery`), CMDB, Service Mapping (`com.snc.servicemapping`), Event Management, and Cloud Provisioning and Governance plugins active; admin on a non-production instance.

### Phase 1 — MID Server, done the right way

| # | Action | Exact path | Proof it worked |
|---|---|---|---|
| 1.1 | Confirm a MID Server cluster (2+ members) exists per zone | **MID Server → Clusters** (`ecc_agent_cluster`), type = Load balancing | Cluster record lists ≥2 members; each member's **Cluster** field is this cluster and no other |
| 1.2 | Give members identical reach | **MID Server → Servers → [MID]** | Same **Supported Applications**, **IP Ranges**, **Capabilities** on every member — required for clustering |
| 1.3 | Tune one setting | **MID Server → Servers → [MID] → Configuration Parameters** | Set `mid.log.level = debug`, restart the service, confirm `agent0.log.0` grows; reset to `info` |
| 1.4 | Prove the thread model | `<agent_dir>/config.xml` | `threads.max` present (default 25); note that `threads.interactive.max`=10 and `threads.expedited.max`=20 — and that no `mid.server.max_concurrent_jobs` parameter exists |

### Phase 2 — Discovery that actually lands in the CMDB

| # | Action | Exact path | Proof it worked |
|---|---|---|---|
| 2.1 | Create credentials for each OS in scope | **Discovery → Credentials** | "Test credential" succeeds from the MID's network path (test the protocol directly from the MID host too) |
| 2.2 | Build a range set, not a copy per schedule | **Discovery → Discovery Ranges** | One range set referenced by every schedule |
| 2.3 | Schedule against the cluster | **Discovery → Discovery Schedules** | **MID Server** field = the cluster, schedule Active, run once |
| 2.4 | Read the run top-down | **Discovery → Status** → History | Status record with probes started/completed; **Discovery Log** related list (`discovery_log`) shows per-target messages; ECC Queue clears |
| 2.5 | Verify the CI, not just "completed" | **Configuration → CIs** (`cmdb_ci_win_server` / `cmdb_ci_linux_server`) | CI exists with `last_discovered` set, `discovery_source` = Discovery, serial + MAC populated |
| 2.6 | Prove identification, not luck | **CMDB → Identification & Reconciliation → Identification Rules** | Re-running discovery produces **no duplicate** — the match is by serial/UUID via IRE, not by "coalesce" on a transform map |

### Phase 3 — Relationships and a business service

| # | Action | Exact path | Proof it worked |
|---|---|---|---|
| 3.1 | Confirm OOB relationship types before inventing any | **Configuration → CI Relationship Types** (`cmdb_rel_type`) | Relationships use shipped types (e.g. `Runs on::Runs`, `Depends on::Used by`) |
| 3.2 | Map an application service | **Service Mapping → Application Services → New**, give it an entry point | Map shows entry point → app tier → database → hosting server, with `cmdb_rel_ci` rows behind it |
| 3.3 | Validate direction | CI form → **Show Relations in Split Layout** | Upstream = what this CI needs; downstream = what breaks if it fails |
| 3.4 | Add governance, not new types | **CI Class Manager → [class] → Relationship Rules** (`cmdb_ci_rel_rule`) | A rule flags a missing mandatory relationship in **CMDB Health → Correctness**. Rules *validate* relationships; patterns, Service Mapping and manual entry *create* them |

### Phase 4 — Cloud, side by side with on-prem

| # | Action | Exact path | Proof it worked |
|---|---|---|---|
| 4.1 | Create a cloud account | **Cloud Provisioning and Governance → Cloud Accounts → New** | Account + service account for one provider (AWS/Azure/GCP) |
| 4.2 | Run cloud discovery | **Cloud Discovery Workspace** or a cloud Discovery schedule | Compute/storage/network CIs in CMDB, tagged for grouping |
| 4.3 | Prove no duplicate estate | CI list filtered by cloud class | Cloud CIs carry the cloud data source — **not** a second copy of the same host discovered by IP |
| 4.4 | Confirm read-only behaviour | Provider console | No resource was created, modified or deleted by discovery |

### Phase 5 — Governance close-out

| # | Action | Proof it worked |
|---|---|---|
| 5.1 | Dedicated integration user (`svc_itom_integration`), least-privilege roles, `web_service_access_only = true` | Never a personal admin account; OAuth client created at **System OAuth → Application Registry** (not "OAuth Providers") |
| 5.2 | Credential inventory table (system, owner, storage location, rotation date) with **no secret values in the repo** | Secrets in ServiceNow encrypted fields / cloud secret manager; only the *reference* is documented |
| 5.3 | Upgrade plan written: Dev → Test/UAT → Prod, with regression scope | Matches the [Upgrade Strategy & Instance Strategy](#upgrade-strategy--instance-strategy) section, and MID auto-upgrade checked post-upgrade (**Version** matches instance on every member) |
| 5.4 | Store-app gap analysis for classes you cannot model OOTB | Each candidate judged on: certified, extends OOB classes (vs forks them), respects existing health and identification rules |
| 5.5 | Debug runbook | MID health → port test from the MID host → credential test → `mid.log.level=debug` + `agent0.log.0` → Discovery Status errors per phase → pattern Debug Mode → CMDB write |

### Completion criteria

You are done when, on one instance, you can show: **one server discovered** (CI created, no duplicate on re-run) → **one service mapped** over it → **one cloud account discovered** without duplicating the estate → **one relationship-governance rule** reporting on correctness → and a written upgrade + credential-rotation plan. That is the chain the interview question "tell me about an ITOM implementation" is actually asking about.


## Quiz

1. What is the difference between an event and an alert?
    <details><summary>Answer</summary>Event = raw data from a monitoring tool; Alert = processed, de-duplicated event ready for human action</details>

2. What table stores raw events?  
    <details markdown="1"><summary>Answer</summary>`em_event`</details>

3. What does a MID Server do in ITOM?  
    <details><summary>Answer</summary>Runs Discovery and Orchestration inside the customer's network, bridging cloud ServiceNow to on-prem systems</details>

4. Name three monitoring tools that can send events to ServiceNow.  
    <details><summary>Answer</summary>SolarWinds, Datadog, Nagios (also SNMP traps, email, REST)</details>

5. What severity value means Critical in Event Management?  
    <details markdown="1"><summary>Answer</summary>`1`</details>

6. What are the three ITOM pillars?
    <details><summary>Answer</summary>ITOM Visibility, ITOM AIOps (Health), ITOM Optimization / Cloud Accelerate — all connected through the CMDB</details>

7. What is the difference between temporal and topological correlation?
    <details><summary>Answer</summary>Temporal = group by time window; Topological = group by CMDB relationships (parent/child CIs)</details>

8. What does Health Log Analysis (HLA) do?
    <details><summary>Answer</summary>Ingests logs, detects patterns/anomalies, converts log patterns to alerts</details>

9. What is the Cloud Services Catalog?
    <details><summary>Answer</summary>Self-service provisioning of cloud resources (VMs, databases, storage) via Service Catalog with policy enforcement</details>

10. What metrics does Cloud Cost Management surface?
    <details><summary>Answer</summary>Cost allocation by business unit, anomaly detection, optimization recommendations (rightsizing, reserved instances), budget tracking</details>

---

## 💡 Memory Aids & Mnemonics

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

- [Discovery guide](../../discovery/discovery-guide/)
- [Service Mapping guide](../../servicemapping/servicemapping-guide/)
- [CMDB guide](../../cmdb/cmdb-guide/)
- [ITSM guide](../../itsm/itsm-guide/)
- [TSOM guide](../../tsom/tsom-guide/)
- [ITOM getting-started](../../../../getting-started/)

---

## Official Learning Resources

### Now Learning (Structured Training)
- [ITOM Fundamentals](https://nowlearning.com/) — Search "IT Operations Management" on Now Learning Portal
- [Event Management Fundamentals](https://nowlearning.com/) — Search "Event Management" on Now Learning Portal
- [Discovery Fundamentals](https://nowlearning.com/) — Search "Discovery" on Now Learning Portal
- [Cloud Management Fundamentals](https://nowlearning.com/) — Search "Cloud Management" on Now Learning Portal
- [Now Assist for ITOM](https://nowlearning.com/) — Search "Now Assist ITOM" on Now Learning Portal

### Product Documentation (Technical Reference)
- [ServiceNow Product Documentation — ITOM](https://docs.servicenow.com/) → Search "IT Operations Management", "Event Management", "Discovery"
- [ServiceNow Product Documentation — Event Management](https://docs.servicenow.com/) → Search "event rules", "alert correlation"
- [ServiceNow Product Documentation — MID Server](https://docs.servicenow.com/) → Search "MID Server"
- [ServiceNow Product Documentation — Cloud Management](https://docs.servicenow.com/) → Search "Cloud Management", "Cloud Cost Management"
- [ServiceNow Product Documentation — Now Assist](https://docs.servicenow.com/) → Search "Now Assist for ITOM"

### Official Videos & Playlists
- [ServiceNow YouTube Channel](https://www.youtube.com/c/ServiceNow) — Search "ServiceNow ITOM", "ServiceNow Event Management", "ServiceNow Discovery", "ServiceNow MID Server"
- [Event Management demo](https://www.youtube.com/results?search_query=servicenow+event+management+demo)
- [Discovery demo](https://www.youtube.com/results?search_query=servicenow+discovery+demo)
- [Cloud Management demo](https://www.youtube.com/results?search_query=servicenow+cloud+management+demo)

## Further learning:

Capabilities this guide does not cover in depth. Bullet points first; the deep dives are added below as they are researched.

- **Service Operations Workspace** — the AIOps/agent surface shared with ITSM: alerts, services, and incidents in one view with a service health panel.
- **Event Management health dashboards** — alert volume, mean time to acknowledge, alert-to-incident ratio, and *service health* per business service; the ratio is what tells you whether alert noise is being suppressed or merely ignored.
- **AIOps / Predictive AIOps** — alert clustering, anomaly detection and root-cause candidates; the value is in the reduction of correlated alerts per incident, so measure that, not the model count.
- **Metric Intelligence** — dynamic thresholds and anomaly-based alerting instead of static ones; needs a baseline period before it is trustworthy.
- **Alert correlation rules and alert aggregation** — the configuration that decides whether 400 alerts become 1 incident; usually the highest-leverage change in the whole module.
- **Service Mapping integration** — alerts attach to business services only when the service topology exists; AIOps without Service Mapping degrades to a flat alert list.
- **Agent Client Collector + MID** — the collection layer; check ECC queue and MID health before blaming correlation.
- **Operational Intelligence dashboards** — service-level rollups for NOC review, distinct from the platform's own health dashboards.


### Service Operations Workspace for ITOM — the operator surface

ITOM does not have its own separate agent UI in current releases; operations work happens in **Service Operations Workspace** (Workspaces › Service Operations Workspace), which is shared with ITSM. The *Overview* tab is the landing surface, and the AIOps dashboards live inside the workspace rather than in the classic ITOM modules.

| Surface | What it answers | Why it matters |
|---|---|---|
| Overview tab | What is on fire right now, by service | The NOC's first screen; should open on service health, not a raw alert list |
| AIOps dashboards | Alert volume, correlation ratio, mean time to acknowledge | Tells you whether correlation is working or the team is just coping |
| Service health view | Which business service is degraded and what feeds it | Only meaningful when Service Mapping exists |
| Alert/incident side-by-side | Was this already actioned? | Prevents duplicate incidents from a correlated alert group |

**The number that matters is alerts per incident**, not alert count. A team drowning in 400 alerts that collapse to 4 incidents has a working correlation rule; one generating 40 incidents from 400 alerts does not, and no dashboard redesign fixes that.

### AIOps dashboards — which question each one answers

| Dashboard | Question | Caveat |
|---|---|---|
| Alert volume / noise | Are we suppressing, or just ignoring? | Volume falling while MTTD rises means alerts were muted, not fixed |
| Anomaly (Metric Intelligence) | Is this outside normal for *this* host? | Needs a real baseline window; new hosts alert spuriously for days |
| Predictive AIOps | What is likely to fail next? | Only as good as the history it trained on; check the training window |
| Root-cause candidates | Which alert is the cause vs the symptom? | Depends on topology from Service Mapping and on correlation rules |

### Where "we get no ITOM data" actually comes from

1. **MID Server** — check the ECC queue depth and MID health first. A saturated or unreachable MID drops events silently instead of erroring.
2. **Agent Client Collector** — for hosts that cannot be probed, verify the agent is checking in before blaming the alert rule.
3. **Event rules / connector** — a registered event with no matching rule looks identical to an event that never arrived.
4. **Correlation rules** — these decide whether 400 alerts become 1 incident; tune here before touching dashboards.

**Breadcrumbs:** All › Event Management (alert rules, correlation), All › Mid Server (health), Workspaces › Service Operations Workspace (consumption).

- **Verify in your instance**: most items above are plugin-gated (e.g. `com.snc.`) or release-specific; check *All › System Applications › All Available Applications* before relying on one.
