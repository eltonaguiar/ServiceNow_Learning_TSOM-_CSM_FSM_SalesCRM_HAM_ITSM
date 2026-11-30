# FSM — Field Service Management

**Agent:** opencode  
**Date:** 2026-11-05  
**Module:** FSM (Field Service Management)  
**App:** FSM  
**Confidence:** verify  

---

## Contents


- [Purpose](#purpose)
- [Prerequisites & Setup](#prerequisites--setup)
- [Where to Find It](#where-to-find-it)
- [Re-usable Code / Metadata](#re-usable-code--metadata)
  - [Scoped Application](#scoped-application)
  - [Meta Data Patterns](#meta-data-patterns)
  - [The re-usable metadata inventory](#the-re-usable-metadata-inventory)
  - [Re-usable Code Snippets](#re-usable-code-snippets)
- [Out-of-Box Features](#out-of-box-features)
- [Key Table Hierarchy](#key-table-hierarchy)
  - [Core Tables](#core-tables)
  - [Table Relationships](#table-relationships)
  - [CMDB Integration](#cmdb-integration)
- [Integrations](#integrations)
- [Key Fields](#key-fields)
- [Common Mistakes](#common-mistakes)
- [Goals, Benefits & Key Metrics](#goals-benefits--key-metrics)
- [Core Concept Diagrams](#core-concept-diagrams)
  - [Work Order Lifecycle State Diagram](#work-order-lifecycle-state-diagram)
  - [Dispatch → Technician → Task Flow](#dispatch--technician--task-flow)
  - [Scheduling and Travel Time Flow](#scheduling-and-travel-time-flow)
- [Lab: Create and Dispatch Your First Work Order](#lab-create-and-dispatch-your-first-work-order)
- [📺 Visual & Video Guides](#-visual--video-guides)
  - [FSM Getting Started](#fsm-getting-started)
- [SLAs, Dashboards & Workspaces](#slas-dashboards--workspaces)
- [Quiz](#quiz)
- [🎓 Official Learning Resources](#-official-learning-resources)
  - [📺 Verified Videos & Playlists](#-verified-videos--playlists)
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

Field Service Management (FSM) is ServiceNow's platform for managing field service operations: dispatching technicians, scheduling work orders, tracking field assets, and managing the complete field service lifecycle from work order creation to closure. FSM is ideal for organizations that send technicians to customer premises—utilities, HVAC, elevator maintenance, appliance repair, telecom field services, and more.

---

## Prerequisites & Setup

**Plugins / Scoped Apps that must be active:**
- `com.snc.field_service` — core FSM scoped application (tables: wm_order, wm_task, wm_territory, wm_agent, wm_crew, wm_schedule_plan; roles: wm_admin, wm_dispatcher, wm_agent, admin)
- `com.snc.cmdb` — CMDB for asset linking and CI relationships on work orders
- `com.snc.service_catalog` — Service Catalog for work order intake and record producer patterns
- `com.snc.fsm_mobile` — Mobile app plugin for Now Mobile technician access
- `com.snc.csm` — CSM integration for case→work order patterns

**Guided Setup:**
- Run **FSM Guided Setup** (All > Field Service Management > Administration > Guided Setup) to configure territories, skills, scheduling rules, and work order types. This is the fastest path to a production-ready instance.

**System properties to consider:**
- `sn_fsm.enable_travel_time` — enable automatic travel time calculation
- `sn_fsm.auto_dispatch` — auto-assign work orders based on territory/skills matrix
- `sn_fsm.scheduling_enabled` — enable the dynamic scheduling engine
- `glide.fsm.use_crews` — enable crew-based assignment
- `sn_fsm.parts_tracking` — enable parts consumption and inventory tracking

**Cross-module dependencies:**
- CMDB (`cmdb_ci`) — asset linking, CI relationships, work order CI population
- CSM (`com.snc.customerservice`) — case↔work order patterns, customer asset context
- ITSM (`com.snc.itsm`) — incident↔work order integration patterns
- Service Catalog (`sc_request`) — work order intake via record producers, order guides
- Inventory/parts management — parts tracking, stockroom configuration
- Time tracking — time entry and timesheet integration

**ACLs related to core tables:**
- **wm_order** (`wm`): read/write by `wm_dispatcher`, `wm_admin`; territory and assigned_agent fields have field-level ACLs
- **wm_task** (`wm`): read/write by `wm_agent`, `wm_dispatcher`; assigned_agent and skill fields have ACLs
- **wm_agent** (`wm`): read/write by `wm_agent`, `admin`; territory and skills M2M table (`sys_user_has_skill`) ACLs
- **wm_territory** (`wm`): read by `wm_dispatcher`, write by `wm_admin`; territory hierarchy and nesting permissions
- **wm_crew** (`wm`): read/write by `wm_admin`; crew membership management

**Breadcrumbs — enable in this order:**
1. Verify `com.snc.field_service` is active (System Definition → Plugins)
2. Configure CMDB assets and CI relationships
3. Set up territories and skills (All > Field Service > Territories / Skills)
4. Define work order types and templates (All > Field Service > Work Order Types / Templates)
5. Configure scheduling rules and constraints (All > Field Service > Scheduling)
6. Enable mobile app plugin and Now Mobile user profiles
7. Enable Service Catalog integration if work order intake from catalog is needed
8. Enable CSM integration if case→work order patterns are required

---

## Where to Find It

| Breadcrumb | Path |
|------------|------|
| Module entry | All > Field Service Management > ... |
| Work Orders | All > Field Service Management > Work Orders > All |
| Tasks | All > Field Service Management > Tasks > All |
| Dispatch Board | All > Field Service Management > Dispatch > Dispatch Board |
| Agents | All > Field Service Management > Agents > All |
| Territories | All > Field Service Management > Administration > Territories |
| Skills | All > Field Service Management > Administration > Skills |
| Scheduling | All > Field Service Management > Administration > Scheduling |
| Administration | All > Field Service Management > Administration > ... |

**Tip:** If menus are missing, verify the `com.snc.field_service` plugin is active (System Definition → Plugins).

---

## Re-usable Code / Metadata

### Scoped Application

FSM ships as a scoped application (`com.snc.field_service`).

| Scope Aspect | Detail |
|--------------|--------|
| Scope name | `com.snc.field_service` |
| Tables | `wm_order`, `wm_task`, `wm_territory`, `wm_agent`, `wm_crew`, `wm_schedule_plan` |
| Roles | `wm_admin`, `wm_dispatcher`, `wm_agent`, `admin` |

### Meta Data Patterns

| Metadata Element | Example | Notes |
|------------------|---------|-------|
| Application menu | `sn_fsm.menu.main` | FSM left-nav root |
| Module | `sn_fsm.menu.work_orders` | Points to work order list |
| Choice list | `sn_fsm.work_order_state` | Draft, Scheduled, Dispatched, In Progress, Completed, Closed |
| UI Policy | `sn_fsm.policy.validate_schedule` | Validates scheduled start/end |
| Business Rule | `sn_fsm.rule.auto_dispatch` | Auto-assigns based on territory/skills |

### The re-usable metadata inventory

FSM runs on structures you build once and dispatch reuses thousands of times:

| Re-usable piece | What it is | Where it lives (breadcrumb) |
|-----------------|------------|------------------------------|
| **Work order & task templates** | Pre-built bundles of tasks (with parts, skills, and estimated duration) for a standard job — "install", "repair visit", "inspection". A dispatcher picks the template instead of composing tasks by hand. | All > Field Service > **Templates** |
| **Territories** | The geographic structure (`wm_territory`) that dispatch, coverage, and reporting all share. Territories nest, so a region defined once serves every schedule under it. | All > Field Service > **Territories** |
| **Skills & the skills matrix** | Skills and levels defined once (`sys_user_has_skill` on agents), matched by auto-assignment against each task's required skills. The matrix is the reusable asset; keep it current or dispatch quality decays silently. | All > Field Service > **Skills** · agent records |
| **Dynamic Scheduling configuration** | The reusable optimisation rules: task ordering and prioritisation, travel-time handling, unassignment/reassignment behaviour. Tuned once, applied to every auto-assignment run. | All > Field Service > **Dynamic Scheduling** |
| **Parts requirements & sourcing rules** | Standard parts lists per task type, plus the rules for which stockroom supplies them — defined per template, consumed by every work order created from it. | On the task template · All > Field Service > **Stockrooms** |
| **Agent schedules & calendars** | Shifts, availability, and time-off structures reused across weeks — dispatch only offers work inside these, so they are shared infrastructure, not per-order data. | All > Field Service > **Agent Schedules** |
| **Crews** | Standing multi-person teams (`wm_crew`) assignable as one unit, reused across orders instead of rebuilding the team each time. | All > Field Service > **Crews** |
| **Questionnaires / checklists** | Safety checks and completion forms defined once and attached to task types — every "gas work" task carries the same checklist. | All > Field Service > **Questionnaires** |
| **Appointment booking windows** | The bookable time windows and booking rules customers see, configured once per service/territory. | All > Field Service > **Appointment Booking** |

### Re-usable Code Snippets

#### Business Rule: Auto-assign Work Order by Territory and Skill

```javascript
(function rule(current, previous) {
    if (current.operation() == 'insert' && current.territory && !current.assigned_agent) {
        var gr = new GlideRecord('wm_agent');
        gr.addQuery('territory', current.territory);
        gr.addQuery('state', 'active');
        gr.addQuery('skills', current.required_skill);
        gr.query();
        if (gr.next()) {
            current.assigned_agent = gr.sys_id;
            current.state = 'dispatched';
            current.scheduled_start = new Date();
        }
    }
})(current, previous);
```

#### UI Policy: Validate Scheduled Dates

```javascript
(function rule(current) {
    if (current.scheduled_start && current.scheduled_end) {
        var start = new Date(current.scheduled_start);
        var end = new Date(current.scheduled_end);
        if (end <= start) {
            g_form.showErrorMsg('scheduled_end', 'End date must be after start date');
            g_form.setMandatory('scheduled_end', true);
        }
    }
    if (current.work_order_type == 'emergency') {
        g_form.setMandatory('priority', true);
        g_form.setMandatory('required_skill', true);
    } else {
        g_form.setMandatory('priority', false);
    }
})(current);
```

#### Script Include: FSM Helper

```javascript
var FSMHelper = Class.create();
FSMHelper.prototype = Object.extendsObject(AbstractAjaxProcessor, {
    getAvailableAgents: function() {
        var territorySysId = this.getParameter('territorySysId');
        var skillSysId = this.getParameter('skillSysId');
        var gr = new GlideRecord('wm_agent');
        gr.addQuery('territory', territorySysId);
        gr.addQuery('state', 'active');
        if (skillSysId) {
            gr.addQuery('skills', skillSysId);
        }
        gr.query();
        var results = [];
        while (gr.next()) {
            results.push({
                sys_id: gr.getValue('sys_id'),
                name: gr.getValue('name'),
                email: gr.getValue('email'),
                phone: gr.getValue('phone')
            });
        }
        return JSON.stringify(results);
    },
    type: 'FSMHelper'
});
```

#### Business Rule: Set Estimated Duration

```javascript
(function rule(current, previous) {
    if (current.operation() == 'insert' && current.work_order_type && !current.estimated_duration) {
        var gr = new GlideRecord('sn_fsm_work_order_type');
        gr.addQuery('sys_id', current.work_order_type);
        gr.query();
        if (gr.next()) {
            current.estimated_duration = gr.getValue('default_duration');
        }
    }
})(current, previous);
```

---

## Out-of-Box Features

| Feature | Description | Where |
|---------|-------------|-------|
| Work Orders | Create and manage field service work orders | All > FSM > Work Orders |
| Tasks | Break work orders into tasks | All > FSM > Tasks |
| Dispatch Board | Visual map-based dispatching | All > FSM > Dispatch > Dispatch Board |
| Agents | Field technician profiles and skills | All > FSM > Agents |
| Territories | Geographic service areas | All > FSM > Administration > Territories |
| Skills | Skill definitions for matching | All > FSM > Administration > Skills |
| Scheduling | Constraint-based scheduling engine | All > FSM > Administration > Scheduling |
| Mobile App | Field technician mobile access | Now Mobile app |
| Travel Time | Automatic travel time calculation | Built into scheduling |
| Parts Management | Track parts used on work orders | All > FSM > Parts |

---

## Key Table Hierarchy

### Core Tables

| Table | Purpose | Extends | Key Fields |
|-------|---------|---------|------------|
| `wm_order` | Work order | `task` | `number`, `state`, `territory`, `scheduled_start`, `scheduled_end`, `assigned_agent` |
| `wm_task` | Work order task | `task` | `number`, `work_order`, `state`, `assigned_agent`, `skill` |
| `wm_agent` | Field technician | `sys_user` | `name`, `territory`, `skills`, `phone`, `email` |
| `wm_territory` | Geographic territory | `task` | `name`, `description`, `manager` |
| `wm_crew` | Crew/team of agents | `task` | `name`, `members` |
| `wm_schedule_plan` | Scheduling plan | `task` | `name`, `constraints`, `optimization_rules` |

### Table Relationships

```
wm_order (Work Order)
    │
    ├──► wm_task (many tasks per work order)
    ├──► wm_agent (assigned agent)
    ├──► wm_territory (service territory)
    │
wm_task
    │
    ├──► wm_order (parent work order)
    ├──► wm_agent (assigned technician)
    │
wm_agent
    │
    ├──► wm_territory (assigned territory)
    ├──► wm_crew (crew membership)
    │
wm_territory
    │
    ├──► wm_agent (agents in territory)
    ├──► wm_order (work orders in territory)
```

### CMDB Integration

| FSM Table | Maps to CMDB Table | Relationship |
|-----------|-------------------|--------------|
| `wm_agent` | `sys_user` | Extends |
| `wm_order` | Standalone | Not a CI |
| `wm_task` | Standalone | Not a CI |

---

## Integrations

| Integration | Direction | Purpose | Protocol |
|-------------|-----------|---------|----------|
| CSM | Inbound | Work orders created from CSM cases | Internal |
| ITSM | Inbound | Work orders created from incidents | Internal |
| Google Maps | Outbound | Travel time and route calculation | Google Maps API |
| Now Mobile | Outbound/Inbound | Field technician mobile app | Now Mobile |
| Parts Inventory | Outbound | Check/consume parts inventory | REST/Internal |
| Billing | Outbound | Push completed work orders to billing | REST/SFTP |
| GPS/Location | Inbound | Real-time agent location | Mobile/GPS |
| Calendar | Outbound | Sync work orders to calendar | iCal/Exchange |

---

## Key Fields

| Table | Field | Type | Why It Matters |
|-------|-------|------|----------------|
| `wm_order` | `number` | String | Auto-number; work order ID |
| `wm_order` | `state` | Choice | Draft → Scheduled → Dispatched → In Progress → Completed → Closed |
| `wm_order` | `work_order_type` | Choice | Installation, Repair, Maintenance, Inspection |
| `wm_order` | `territory` | Reference | Primary routing constraint |
| `wm_order` | `scheduled_start` | Date/Time | When work is scheduled to begin |
| `wm_order` | `scheduled_end` | Date/Time | When work is scheduled to end |
| `wm_order` | `assigned_agent` | Reference | Technician assigned |
| `wm_order` | `required_skill` | Reference | Required skill for the work |
| `wm_task` | `work_order` | Reference | Parent work order |
| `wm_task` | `state` | Choice | Task lifecycle state |
| `wm_task` | `skill` | Reference | Skill required for task |
| `wm_agent` | `territory` | Reference | Primary service territory |
| `wm_agent` | `skills` | Reference (M2M) | Skills the agent possesses |
| `wm_territory` | `name` | String | Territory name |

---

## Common Mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| No territories defined | Work orders can't be scheduled | Create territories first |
| No skills assigned to agents | Skill matching fails | Add skills to agent profiles |
| Testing only as dispatcher | Agent experience untested | Test as agent in Now Mobile |
| Not setting scheduled dates | Scheduling engine can't place work | Always set start/end dates |
| Work order without territory | Order stays unassigned | Always assign territory |
| Ignoring travel time | Technician arrives late | Enable travel time calculation |
| Creating tasks without work order | Orphaned tasks | Always link task to work order |

---

## Goals, Benefits & Key Metrics

| Goal / Metric | Description | Example Value |
|-------------|-------------|---------------|
| First-Time Fix Rate | % of work orders resolved on first visit | 45% |
| Mean Time to Dispatch | Time from work order creation to agent assignment | 1.5 hours |
| Travel Time % | % of work day spent traveling | 20% |
| Work Order Completion Rate | % of work orders completed on schedule | 88% |
| SLA Compliance % | Work orders meeting scheduled dates/times | 93% |
| Technician Utilization | % of available hours worked on billable WOs | 70% |
| Parts Availability Rate | % of jobs with required parts on-hand | 85% |
| Mean Time Between Work Orders | Average time between successive WOs for same territory | 14 days |

---

## Core Concept Diagrams

### Work Order Lifecycle State Diagram
```mermaid
stateDiagram-v2
    [ star ] --> Draft
    Draft --> Scheduled : Schedule created
    Scheduled --> Dispatched : Agent assigned
    Dispatched --> In Progress : Technician en route / arrived
    In Progress --> Completed : Task finished
    Completed --> Closed : All tasks done, parts returned
    Closed --> [ star ]
    Draft --> Canceled : Cancelled before scheduling
    Canceled --> [ star ]

    note right of Draft: Territory and skills required
    note right of Completed: Time entries captured
    note right of Closed: SLA fulfilled / breach checked
```

### Dispatch → Technician → Task Flow
```mermaid
graph TD
    subgraph "Dispatch Board"
        DB[Dispatch Board]
    end
    subgraph "Technician"
        TECH[Technician  plus  Skills  plus  Territory]
    end
    subgraph "Task"
        TSK[Work Order Task]
    end
    DB -->|Auto-assign| TECH
    TECH -->|Start work| TSK
    TSK -->|Update state| DB
    TSK -->|Consume parts| Inventory[Parts Inventory]
    TSK -->|Log time| Time[Time Entries]
```

### Scheduling and Travel Time Flow
```mermaid
graph TD
    subgraph "Constraints"
        SK[Skills Required]
        TR[Territory Boundary]
        AV[Agent Availability]
        TT[Travel Time Estimate]
    end
    subgraph "Optimization Engine"
        OE[Dynamic Scheduling Engine]
    end
    SK --> OE
    TR --> OE
    AV --> OE
    OE -->|Place work order| WO[Work Order]
    WO --> TT[Travel Time Added to Schedule]
    TT -->|Adjust start or end| AV
```

---

## Lab: Create and Dispatch Your First Work Order

1. **Navigate** to All > Field Service Management > Work Orders > All
2. **Click New** and fill:
   - Work Order Type: Installation
   - Territory: Select existing (or create one first)
   - Required Skill: Select skill (e.g., "Fiber Installation")
   - Scheduled Start: Tomorrow 9:00 AM
   - Scheduled End: Tomorrow 11:00 AM
   - Priority: High
   - Short Description: Install fiber ONT at customer premises
3. **Submit** and note the work order number
4. **Open** the work order → change State to "Dispatched"
5. **Assign** an agent with matching skill and territory
6. **Create** a task under the work order:
   - Task Type: Installation
   - Assigned Agent: Same agent
   - Skill: Fiber Installation
7. **Change** task state to "In Progress" then "Completed"
8. **Change** work order state to "Completed"
9. **Verify** in Related Lists: Tasks, Parts, Time Entries


---


## 📺 Visual & Video Guides

### FSM Getting Started
<div style="text-align: center; margin: 1.5rem 0;">
  <iframe width="560" height="315" src=" title="FSM Getting Started" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

Fallback link: [FSM Getting Started]()

---



## SLAs, Dashboards & Workspaces

**SLA Support**: FSM uses the `task_sla` table for work order SLA tracking. SLA definitions are managed at **All > Service Level Management > SLA Definitions**. SLA compliance is checked against work order scheduled start/end times. Module-specific SLA metrics include on-time completion rate and time-to-dispatch, influenced by territory assignment, skill matching, and travel time calculations.

**OOTB Dashboards**: FSM OOTB dashboards are accessible at **All > Field Service Management > Dashboards**. Key dashboards include the **Dispatch Board** (shows real-time agent-task mapping, territory coverage, and SLA breach indicators) and the Scheduling dashboard (displays travel time, resource utilization, and work order completion rates).

**OOTB Workspaces**: 
- **Field Service Management Workspace** - **All > Field Service Management > Dispatch > Dispatch Board**

## Quiz

1. What is the difference between a work order, a task, and an assignment?
<details><summary>Answer</summary>Work Order = Overall job; Task = Specific action; Assignment = Link to tech.</details>

2. What are the three main scheduling constraints in FSM?
<details><summary>Answer</summary>Skills, Availability, Territory.</details>

3. Which table stores field technicians?
<details><summary>Answer</summary>sys_user (with wm_agent role).</details>

4. What happens if a work order has no territory?
<details><summary>Answer</summary>Cannot be automatically dispatched via territory-based rules.</details>

5. How does the dispatch board use the map?
<details><summary>Answer</summary>Shows real-time location of agents vs tasks.</details>

---

---

---

## 🎓 Official Learning Resources

To avoid unofficial or outdated content, always use these validated official ServiceNow sources:

### 📺 Verified Videos & Playlists

### Quick Start Guide
For those new to the module, we recommend starting with this official overview:
<div style="text-align: center; margin: 1.5rem 0;">
  <iframe width="560" height="315" src="https://www.youtube.com/embed/u_GMNLZb7EI" title="Field Service Management Beginner Overview" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>
Fallback link: [Field Service Management Official Overview](https://www.youtube.com/watch?v=u_GMNLZb7EI)


- [Field Service Management (FSM) playlist](https://www.youtube.com/playlist?list=PLkGSnjw5y2U7Mx9SW5D-Z0dWoCJPW6x7w)
- [ServiceNow Exchange: Field Service Management](https://www.youtube.com/playlist?list=PLkGSnjw5y2U4Jr79oiRP0sCXkHND8gLGs)
- [Episode 1 — Introduction](https://www.youtube.com/watch?v=u_GMNLZb7EI)
- [Episode 2 — Implementation Leading Practices](https://www.youtube.com/watch?v=6n3ClFZaTA0)
- [Episode 4 — Work Order Management](https://www.youtube.com/watch?v=UJechLZQRfY)

### The Authoritative Path
1. **Now Learning (Structured Training)**
   - The only official source for certification paths and structured video courses.
   - [Go to Now Learning Portal](https://nowlearning.com/) $\rightarrow$ Search for "Field Service Management"
   
2. **Product Documentation (Technical Reference)**
   - The definitive source for every table, field, and OOB behavior.
   - [ServiceNow Product Documentation](https://docs.servicenow.com/) $\rightarrow$ Search for "Field Service Management"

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

- [CSM guide](../../csm/csm-guide/)
- [ITSM guide](../../itsm/itsm-guide/)
- [HAM guide](../../ham/ham-guide/)
- [CMDB guide](../../cmdb/cmdb-guide/)
- [FSM getting-started](../../../../getting-started/fsm/)

---

## Further learning:

Capabilities this guide does not cover in depth. Bullet points first; the deep dives are added below as they are researched.

- **FSM Workspace / Dispatcher Workspace** — dispatcher view of territories, work orders and task assignment; the scheduling cockpit rather than a list.
- **FSM dashboards** — work-order ageing, first-time-fix rate, travel time, and schedule adherence; travel time is usually the largest hidden cost.
- **Now Mobile / offline mode** — field agents work without connectivity and sync later; offline behaviour is the most common source of duplicate task updates.
- **Territory, crew and skill modelling** — the data model that decides whether scheduling can be automated at all.
- **Advanced scheduling / optimisation** — constraint-based scheduling (travel, skills, parts) versus manual drag-and-drop dispatch.
- **Inventory and stockrooms for field parts** — integrates with Hardware Asset Management so a part consumed on a work order decrements the right stockroom.
- **Calendar and email integrations** — Outlook/Google Calendar sync for agent availability.
- **Service locations and geocoding** — address validation is a prerequisite for any distance-based scheduling.

- **Verify in your instance**: most items above are plugin-gated (e.g. `com.snc.`) or release-specific; check *All › System Applications › All Available Applications* before relying on one.
