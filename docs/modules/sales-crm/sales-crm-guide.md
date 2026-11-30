<img src="https://api.elbstream.com/logos/isin/US81762P1021" alt="ServiceNow Logo" width="200" style="display: block; margin: 0 auto;" />

# Sales CRM

**Agent:** opencode
**Date:** 2026-11-05
**Module:** Sales CRM
**App:** Sales (ServiceNow Sales)
**Confidence:** verify

---

## Contents


- [Purpose](#purpose)
- [Workflow, Orchestration & Platform Capabilities](#workflow-orchestration--platform-capabilities)
  - [End-to-End Lead-to-Cash & Lifecycle Orchestration](#end-to-end-lead-to-cash--lifecycle-orchestration)
  - [Workflow Engine & Guided Approval Automation](#workflow-engine--guided-approval-automation)
  - [Business Rules & Deterministic Automation](#business-rules--deterministic-automation)
  - [AI Agent & AI Control Tower Orchestration](#ai-agent--ai-control-tower-orchestration)
  - [IntegrationHub & Connected Systems](#integrationhub--connected-systems)
  - [Data Model & Workflow Data Fabric](#data-model--workflow-data-fabric)
  - [Reporting, Dashboards & AI Insights](#reporting-dashboards--ai-insights)
  - [Portal & UX (Sales Workspace)](#portal--ux-sales-workspace)
  - [Order & Jeopardy Orchestration](#order--jeopardy-orchestration)
- [Where to Find It](#where-to-find-it)
- [Prerequisites & Setup](#prerequisites--setup)
  - [Required Plugins / Scoped Apps](#required-plugins--scoped-apps)
  - [Guided Setup](#guided-setup)
  - [System Properties to Consider](#system-properties-to-consider)
  - [Cross-Module Dependencies](#cross-module-dependencies)
  - [ACLs Related to Core Tables](#acls-related-to-core-tables)
  - [Breadcrumbs — Enable First](#breadcrumbs--enable-first)
  - [Installing Sales CRM in a PDI](#installing-sales-crm-in-a-pdi)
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
- [Integrations — OAuth 2.0 & Webhooks for Sales CRM](#integrations--oauth-20--webhooks-for-sales-crm)
  - [OAuth 2.0 — Let an external system call Sales CRM APIs](#oauth-20--let-an-external-system-call-sales-crm-apis)
  - [Webhooks — Push Sales CRM events to external systems](#webhooks--push-sales-crm-events-to-external-systems)
  - [RESTMessageV2 vs IntegrationHub Spoke for Sales CRM](#restmessagev2-vs-integrationhub-spoke-for-sales-crm)
- [Common Mistakes](#common-mistakes)
- [Lab: Create Your First Sales Opportunity](#lab-create-your-first-sales-opportunity)
- [Goals, Benefits & Key Metrics](#goals-benefits--key-metrics)
- [Core Concept Diagrams](#core-concept-diagrams)
  - [Diagram 1: Lead → Opportunity → Quote → Order (State Machine)](#diagram-1-lead--opportunity--quote--order-state-machine)
  - [Diagram 2: Account → Contact → Lead → Opportunity (Data Hierarchy)](#diagram-2-account--contact--lead--opportunity-data-hierarchy)
  - [Diagram 3: Sales Pipeline Stages (Weighted Forecast)](#diagram-3-sales-pipeline-stages-weighted-forecast)
  - [Diagram 4: Quote → Order → Service (Quote-to-Cash-to-Service Loop)](#diagram-4-quote--order--service-quote-to-cash-to-service-loop)
  - [Diagram 5: Account → Opportunity → Quote → Order (Account-to-Order Flow)](#diagram-5-account--opportunity--quote--order-account-to-order-flow)
  - [Diagram 6: Case Management Lifecycle](#diagram-6-case-management-lifecycle)
- [SLAs, Dashboards & Workspaces](#slas-dashboards--workspaces)
  - [SLA Support](#sla-support)
  - [Out-of-Box Dashboards](#out-of-box-dashboards)
  - [Out-of-Box Workspaces](#out-of-box-workspaces)
- [Quiz](#quiz)
- [📺 Visual & Video Guides](#-visual--video-guides)
  - [Comprehensive Overview: Sales and Order Management](#comprehensive-overview-sales-and-order-management)
  - [Getting Started Webinar](#getting-started-webinar)
  - [Detailed Demo: Lead to Order](#detailed-demo-lead-to-order)
- [🗺️ Conceptual Flow (Lead-to-Cash)](#conceptual-flow-lead-to-cash)
- [🎓 Official Learning Resources](#official-learning-resources)
  - [📺 Verified Videos & Playlists](#verified-videos-playlists)
  - [🚀 Quick Start Guide](#quick-start-guide)
  - [🚀 The Authoritative Path](#the-authoritative-path)
- [💡 Memory Aids & Mnemonics](#memory-aids-mnemonics)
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

ServiceNow Sales CRM is the platform's customer relationship management application, built on the same ServiceNow platform as ITSM and CSM but optimized for sales pipeline management. Sales CRM tracks leads, opportunities, accounts, contacts, quotes, and orders—giving sales teams a single system of record from prospect to closed deal. Unlike traditional CRMs, ServiceNow Sales CRM integrates natively with ITSM, CSM, and FSM, enabling quote-to-cash-to-service workflows in one platform.

---

## Workflow, Orchestration & Platform Capabilities

ServiceNow Sales CRM inherits its core orchestration capabilities from the underlying ServiceNow platform's workflow-driven architecture, uniting deterministic workflows, agentic AI orchestration, and cross-system automation on a single data model.

### End-to-End Lead-to-Cash & Lifecycle Orchestration

Connects pre-sales (leads, opportunities, territories), CPQ (quoting, pricing, approvals, contracts), order capture and fulfillment, post-sales changes (move, add, change, disconnect, renewals), and RMAs without manual handoffs or separate syncs across disconnected tools. Every stage transition, approval, and fulfillment step is tracked on the same record, so revenue operations sees one continuous lifecycle instead of fragmented toolchains.

### Workflow Engine & Guided Approval Automation

Uses ServiceNow's no-code/low-code workflow engine (such as Flow Designer) to sequence tasks, route multi-step approvals (e.g., quote/pricing exceptions), and coordinate work across front-, middle-, and back-office teams. Approval steps can be chained, escalated, and audited centrally, with guided next-step prompts that keep deals moving.

### Business Rules & Deterministic Automation

Server-side business rules enforce data integrity and deterministic behavior on every write path — form, API, import, or integration. In Sales CRM, business rules auto-create opportunities from qualified leads, validate quote fields, update account last-contact dates, and trigger downstream fulfillment. Rules run before, after, or asynchronously, giving administrators precise control over when logic executes.

### AI Agent & AI Control Tower Orchestration

Allows AI agents and AI specialists to trigger, govern, and sequence actions across workflows — such as qualifying leads, automating follow-ups, assisting with quote configuration, and handling order/invoice cases — under centralized security and risk guardrails. The AI Control Tower provides observability and policy enforcement so agentic actions remain auditable and compliant.

### IntegrationHub & Connected Systems

IntegrationHub spokes connect Sales CRM to external and back-office systems (ERP, billing, fulfillment, e-signature, revenue intelligence tools like Outreach) using reusable, low-code integrations. RESTMessageV2 remains available for custom server-side callouts, while spokes provide operations-team-friendly maintenance and monitoring. Together they form the workflow data fabric that keeps customer and operational data in sync.

### Data Model & Workflow Data Fabric

Unifies customer data with operational data across the enterprise on a single data model. Sales CRM tables (`sn_sales_account`, `sn_sales_contact`, `sn_sales_lead`, `sn_sales_opportunity`, `sn_sales_quote`, `sn_sales_order`) extend the core `task` table and share references with CMDB (`sn_sales_product` extends `cmdb_ci`), so quotes, orders, and service records stay linked. Zero-copy connectors and the shared schema eliminate redundant syncs and preserve one source of truth.

### Reporting, Dashboards & AI Insights

Out-of-box dashboards surface pipeline health, forecast accuracy, quota attainment, win rate, and sales cycle length. Reports can be built on any Sales CRM table, and AI-powered insights (predictive forecasting, next-best-action, anomaly detection) layer on top of the same data model. Performance is measurable at rep, team, and regional levels without exporting data to external BI tools.

### Portal & UX (Sales Workspace)

The Sales Workspace provides a role-based, console-like experience that brings leads, opportunities, quotes, orders, and approvals into one workspace. Portal and UX patterns follow ServiceNow's Next Experience design system, supporting guided navigation, quick-create actions, contextual intelligence, and mobile-friendly layouts so sellers spend time selling rather than searching.

### Order & Jeopardy Orchestration

Automates order fulfillment workflows, tracks order milestones, and flags or manages exceptions ("jeopardy management") and order/invoice cases in a unified workspace. Jeopardy alerts escalate stalled orders, while orchestration plans decompose commercial products into domain orders and tasks, ensuring fulfillment stays aligned with what was sold.

---

## Where to Find It

| Breadcrumb | Path |
|------------|------|
| Module entry | All > Sales > ... |
| Accounts | All > Sales > Accounts > All |
| Contacts | All > Sales > Contacts > All |
| Leads | All > Sales > Leads > All |
| Opportunities | All > Sales > Opportunities > All |
| Quotes | All > Sales > Quotes > All |
| Orders | All > Sales > Orders > All |
| Products | All > Sales > Products > All |
| Price Lists | All > Sales > Administration > Price Lists |
| Administration | All > Sales > Administration > ... |

**Tip:** If menus are missing, verify the `com.snc.sales` plugin is active (System Definition → Plugins).

---

## Prerequisites & Setup

Before you can use Sales CRM, ensure the following are in place.

### Required Plugins / Scoped Apps

| Plugin / App | ID | Required? | Notes |
|---|---|---|---|
| **ServiceNow Sales** | `com.snc.sales` | ✅ Yes | Core Sales CRM application. Installs scoped app `sn_sales`. |
| **ServiceNow Sales & Order Management** | `com.snc.som` | Conditional | Required for quote-to-order and product catalog features; includes `sn_sales` plus `sn_som` scope. |
| **IntegrationHub** | `com.glide.integrationhub` | Recommended | For connecting to ERP, CRM, e-signature, payment gateways via spokes. |
| **IntegrationHub Spokes (ERP, DocuSign, Stripe, etc.)** | Various | As needed | One per external system (SAP, Oracle, NetSuite, DocuSign, Stripe, etc.). |

### Guided Setup

Sales CRM does **not** ship a dedicated Guided Setup wizard. Configuration is done through the **Administration** module (All > Sales > Administration). Key setup steps:

1. **Activate roles**: Assign `sn_sales.admin` to administrators, `sn_sales.user` to sales reps, `sn_sales.reader` to viewers.
2. **Configure Price Lists**: Create price lists and pricing rules (Administration > Price Lists).
3. **Set up Lead/Opportunity Stages**: Customize choice lists `sn_sales.lead_status` and `sn_sales.opportunity_stage` to match your sales process.
4. **Define Products & Price Lists**: Create products (`sn_sales_product`) and associate with price lists.
5. **Enable Email Integration**: Configure inbound/outbound email for lead creation and quote delivery (System Mailboxes + Email Accounts).
6. **Configure Quote Templates**: Set up standard quote structures and terms (Administration > Quote Templates).

### System Properties to Consider

| Property | Default | Description |
|---|---|---|
| `sn_sales.auto_create_opportunity` | `true` | Auto-create opportunity when lead is qualified. |
| `sn_sales.quote_validity_days` | `30` | Default validity period for new quotes. |
| `sn_sales.opportunity_stage_default` | `prospecting` | Default stage for new opportunities. |
| `sn_sales.enable_email_notifications` | `true` | Enables quote/order email notifications. |
| `glide.ui.escape_text` | `true` | Security: escape HTML in sales fields; disable only if you trust all input. |

### Cross-Module Dependencies

| Dependent Module | Why It Matters | Integration Point |
|---|---|---|
| **ITSM** | Create incident from opportunity risk; link problems to accounts | `sn_sales_account` ↔ `account` (core) |
| **CSM** | Won opportunity → create CSM case for onboarding/service | Business Rule: `sn_sales.rule.create_csm_case` |
| **FSM** | Order fulfillment → create Work Order for field delivery | Business Rule: `sn_sales.rule.create_work_order` |
| **HAM** | Track assets sold through quotes/orders | `sn_sales_order` → `alm_asset` via decomposition |
| **CMDB** | Products extend `cmdb_ci`; account CI relationships | `sn_sales_product` extends `cmdb_ci` |

### ACLs Related to Core Tables

| Table | Key ACLs | Typical Roles |
|---|---|---|
| `sn_sales_account` | `create`, `read`, `write`, `delete` | `sn_sales.admin`, `sn_sales.user` (read/write own), `sn_sales.reader` (read) |
| `sn_sales_contact` | `create`, `read`, `write`, `delete` | Same as account |
| `sn_sales_lead` | `create`, `read`, `write`, `delete` | `sn_sales.admin`, `sn_sales.user` (create/read/write own) |
| `sn_sales_opportunity` | `create`, `read`, `write`, `delete` | `sn_sales.admin`, `sn_sales.user` (read/write assigned) |
| `sn_sales_quote` | `create`, `read`, `write`, `delete` | `sn_sales.admin`, `sn_sales.user` (read/write on own opportunities) |
| `sn_sales_order` | `create`, `read`, `write`, `delete` | `sn_sales.admin` (orders typically created from accepted quote) |

**Tip:** ACLs are scoped under `sn_sales`. Admins can override via `security_admin` but prefer role-based assignment.

### Breadcrumbs — Enable First

1. **Activate Plugin**: System Definition > Plugins > Search `com.snc.sales` > Activate (requires `admin` role, instance restart may be needed).
2. **Assign Roles**: User Administration > Users > [sales users] > Edit > Add `sn_sales.user` (and `sn_sales.admin` for leads).
3. **Verify Module Visibility**: Impersonate a sales user > All > Sales > verify Accounts, Contacts, Leads, Opportunities, Quotes, Orders appear.
4. **Configure Email** (if using lead-from-email): System Mailboxes > New > configure inbound for lead creation.
5. **Set Up Price Lists**: All > Sales > Administration > Price Lists > create at least one active price list.

### Installing Sales CRM in a PDI

<details markdown="1"><summary>Click to expand — how to install Sales CRM modules in a free Personal Developer Instance (PDI)</summary>

You can install plugins/apps on a ServiceNow PDI in two places: directly inside your PDI via Application Manager, or from the ServiceNow Developer Portal if a plugin does not appear inside the instance.

**Method 1 — Inside Your PDI (Application Manager)**

Use this method first for standard platform plugins and available applications.

1. **Open Plugins:** log in as admin, open the All menu → **System Applications > All Available Applications > All** (or type `Plugins` into the filter navigator).
2. **Search by name or ID:** enter the app name or ID (e.g. `sn_ind_tmt_orm` for Order Management, or search Lead Management / Opportunity Management / Quote Management).
3. **Install with demo data:** click **Install** (or **Activate**) on the plugin card, check **Load demo data** if you want sample records, and confirm.
4. **Refresh your menu:** once installation finishes, refresh the browser so the new Sales CRM modules appear in the All menu.

**Method 2 — From the Developer Portal (for missing plugins)**

If a plugin is hidden in Application Manager or prompts you to visit the ServiceNow Store:

1. **Go to Manage My Instance:** sign in to the ServiceNow Developer Site → **Manage my Instance** (top-right), or profile icon → **Activate Plugin**, then scroll to **Plugins for your Instance**.
2. **Filter and activate:** search the plugin name, open the card, click **Activate** (choose *Activate with demo data* if offered).
3. **Wait for email confirmation:** activation runs in the background and emails you when done, then reload your PDI.

**Exact Store app names / IDs for Sales & Order Management (SOM)**

ServiceNow does not package Sales CRM as a single Store app — it is modular. Search these exact names/IDs in Application Manager or the Developer Portal:

| Functional area | Store app name | Application/Plugin ID |
|---|---|---|
| Foundation | CRM Core (Lead to Cash Core) | `sn_l2c_core` |
| Leads | Lead Management | `sn_lead_mgmt` (+ Lead Management Data Model) |
| Opportunities | Opportunity Management | `sn_opty_mgmt` |
| Opportunity data | Opportunity Management Data Model | `sn_opty_mgmt_core` |
| Quotes (CPQ) | Quote Management | `sn_quote_mgmt` (+ Data Model `sn_quote_mgmt_core`) |
| Orders | Order Management | `sn_ind_tmt_orm` |
| Catalog & pricing | Product Catalog Management Core | `sn_prd_pm` |
| Catalog advanced | Product Catalog Advanced | `sn_prd_pm_adv` |
| Pricing engine | Price Management | `sn_csm_pricing` |

**Recommended install order / tips**

- Start with **Order Management** (`sn_ind_tmt_orm`) or **Opportunity Management** (`sn_opty_mgmt`) — Order Management pulls shared dependencies (CRM Core `sn_l2c_core`, Price Management `sn_csm_pricing`, Product Catalog Core `sn_prd_pm`).
- **Install data models first if prompted:** if an app fails to activate, install its corresponding data-model plugin (e.g. `sn_opty_mgmt_core`, `sn_quote_mgmt_core`) first.
- **Check both locations:** Lead and Opportunity Management are distributed as Store apps; if an ID does not show in Application Manager or Developer Portal → Activate Plugin, it is restricted from free PDIs.

**Important PDI caveats**

- There is **no single "Sales CRM" switch** — Sales and Order Management (SOM) must be installed piece by piece (Lead, Opportunity, Quote, Order, Product Catalog) plus their required data models.
- If an app does not appear in either Application Manager or the Developer Portal plugin list, it is a **paid / Store-entitled** app that cannot be installed on a free PDI.

</details>

---

## Re-usable Code / Metadata

### Scoped Application

ServiceNow Sales CRM ships as a scoped application.

| Scope Aspect | Detail |
|--------------|--------|
| Scope name | `com.snc.sales` |
| Tables | `sn_sales_account`, `sn_sales_contact`, `sn_sales_lead`, `sn_sales_opportunity`, `sn_sales_quote`, `sn_sales_order`, `sn_sales_product` |
| Roles | `sn_sales.admin`, `sn_sales.user`, `sn_sales.reader`, `admin` |

### Meta Data Patterns

| Metadata Element | Example | Notes |
|------------------|---------|-------|
| Application menu | `sn_sales.menu.main` | Sales left-nav root |
| Module | `sn_sales.menu.opportunities` | Points to opportunity list |
| Stage | `sn_sales.opportunity_stage` | Prospecting, Qualification, Proposal, Negotiation, Closed Won, Closed Lost |
| Choice list | `sn_sales.lead_status` | New, Contacted, Qualified, Unqualified |
| UI Policy | `sn_sales.policy.validate_quote` | Validates quote before submission |
| Business Rule | `sn_sales.rule.auto_create_opportunity` | Creates opportunity from qualified lead |

### The re-usable metadata inventory

In Sales & Order Management, the catalog *is* the reusable metadata — orders are just instantiations of it:

| Re-usable piece | What it is | Where it lives (breadcrumb) |
|-----------------|------------|------------------------------|
| **Product specifications** | The reusable definition of what a product *is* (a fibre line, a handset, a licence) with its characteristics — defined once, sold through many offerings, decomposed the same way every time. | All > Sales and Order Management > **Product Specifications** |
| **Characteristics & values** | The shared attribute vocabulary (bandwidth, colour, term length, region) with allowed values. One characteristic definition serves every specification, offering, quote, and order that touches it — this is the module's deepest reuse. | On specifications / offerings (Characteristics) |
| **Product offerings** | The sellable packaging of specifications: bundles, eligibility, and commercial terms layered over the same underlying specs. Many offerings, one spec. | All > Sales and Order Management > **Product Offerings** |
| **Price lists & pricing rules** | Prices live in price lists and pricing matrices/rules, never on the quote: a price change is made once in the list and every new quote and order reads it. | All > Sales and Order Management > **Pricing** |
| **Decomposition rules** | The reusable mapping from what was sold to what must be fulfilled: one commercial product decomposes into domain orders and tasks the same way on every order. Change the rule, change all future fulfilment. | On the specification / offering (Decomposition) |
| **Orchestration plans & order task templates** | The fulfilment plan definitions per product — sequence, dependencies, jeopardy points, instantiated per order line instead of being designed per order. | All > Sales and Order Management > **Order Management** (plan definitions) |
| **Quote & order templates** | Standard quote structures and terms reused across opportunities, so sellers start from the approved pattern rather than a blank page. | All > Sales and Order Management > **Quotes** |
| **TM Forum API contracts** | The catalog/order APIs (TMF620 catalog, TMF622 ordering, TMF641 service ordering) are fixed contracts: every channel and integration reuses the same definitions, which is what makes multi-channel selling possible. | Developer / API documentation for the SOM applications |

### Re-usable Code Snippets

#### Business Rule: Auto-create Opportunity from Qualified Lead

```javascript
(function rule(current, previous) {
    if (current.operation() == 'insert' && current.status == 'qualified' && !current.opportunity) {
        var gr = new GlideRecord('sn_sales_opportunity');
        gr.initialize();
        gr.name = 'Opportunity for ' + (current.company || current.first_name + ' ' + current.last_name);
        gr.account = current.company;
        gr.contact = current.sys_id;
        gr.stage = 'prospecting';
        gr.amount = current.estimated_value;
        gr.expected_close_date = new Date();
        gr.expected_close_date.setMonth(gr.expected_close_date.getMonth() + 1);
        gr.source_lead = current.sys_id;
        gr.insert();
        current.opportunity = gr.sys_id;
        current.update();
    }
})(current, previous);
```

#### UI Policy: Validate Quote Before Submission

```javascript
(function rule(current) {
    if (current.quote_status == 'submitted') {
        if (!current.valid_until) {
            g_form.showErrorMsg('valid_until', 'Valid until date is required when submitting a quote');
            g_form.setMandatory('valid_until', true);
        }
        if (!current.terms_and_conditions) {
            g_form.showErrorMsg('terms_and_conditions', 'Terms and conditions must be accepted');
            g_form.setMandatory('terms_and_conditions', true);
        }
    }
})(current);
```

#### Script Include: Sales Helper

```javascript
var SalesHelper = Class.create();
SalesHelper.prototype = Object.extendsObject(AbstractAjaxProcessor, {
    getOpportunityPipeline: function() {
        var gr = new GlideRecord('sn_sales_opportunity');
        gr.addQuery('stage', '!=', 'closed_won');
        gr.addQuery('stage', '!=', 'closed_lost');
        gr.addQuery('stage', '!=', 'abandoned');
        gr.query();
        var total = 0;
        var count = 0;
        while (gr.next()) {
            total += parseFloat(gr.getValue('amount') || 0);
            count++;
        }
        return JSON.stringify({
            total_pipeline: total,
            open_opportunities: count,
            average_deal_size: count > 0 ? total / count : 0
        });
    },
    type: 'SalesHelper'
});
```

#### Business Rule: Update Account Last Contact Date

```javascript
(function rule(current, previous) {
    if (current.operation() == 'insert' && current.account) {
        var gr = new GlideRecord('sn_sales_account');
        gr.addQuery('sys_id', current.account);
        gr.query();
        if (gr.next()) {
            gr.last_contact_date = new Date();
            gr.update();
        }
    }
})(current, previous);
```

---

## Out-of-Box Features

| Feature | Description | Where |
|---------|-------------|-------|
| Accounts | B2B customer accounts | All > Sales > Accounts |
| Contacts | Individual contacts | All > Sales > Contacts |
| Leads | Sales leads/prospects | All > Sales > Leads |
| Opportunities | Sales opportunities/deals | All > Sales > Opportunities |
| Quotes | Formal price quotes | All > Sales > Quotes |
| Orders | Confirmed sales orders | All > Sales > Orders |
| Products | Product catalog | All > Sales > Products |
| Price Lists | Pricing by product | All > Sales > Administration > Price Lists |
| Lead Stages | Lead lifecycle stages | All > Sales > Administration > Lead Stages |
| Opportunity Stages | Opportunity pipeline stages | All > Sales > Administration > Opportunity Stages |
| Sales Dashboard | Sales performance dashboard | All > Sales > Dashboards |

---

## Key Table Hierarchy

### Core Tables

| Table | Purpose | Extends | Key Fields |
|-------|---------|---------|------------|
| `sn_sales_account` | Customer account | `task` | `name`, `account_number`, `industry`, `annual_revenue`, `parent_account` |
| `sn_sales_contact` | Individual contact | `sys_user` | `first_name`, `last_name`, `email`, `phone`, `account` |
| `sn_sales_lead` | Sales lead | `task` | `company`, `first_name`, `last_name`, `email`, `status`, `estimated_value` |
| `sn_sales_opportunity` | Sales opportunity | `task` | `name`, `account`, `contact`, `stage`, `amount`, `expected_close_date`, `source_lead` |
| `sn_sales_quote` | Formal quote | `task` | `opportunity`, `valid_until`, `total_amount`, `quote_status` |
| `sn_sales_order` | Confirmed order | `task` | `quote`, `account`, `order_date`, `total_amount`, `order_status` |
| `sn_sales_product` | Product | `cmdb_ci` | `name`, `sku`, `description`, `list_price` |

### Table Relationships

```
sn_sales_account
    │
    ├──► sn_sales_contact (one account → many contacts)
    ├──► sn_sales_opportunity (one account → many opportunities)
    ├──► sn_sales_order (one account → many orders)
    │
sn_sales_lead
    │
    ├──► sn_sales_opportunity (qualified lead → opportunity)
    │
sn_sales_opportunity
    │
    ├──► sn_sales_quote (one opportunity → many quotes)
    ├──► sn_sales_contact (primary contact)
    │
sn_sales_quote
    │
    ├──► sn_sales_order (accepted quote → order)
    │
sn_sales_product
    │
    ├──► sn_sales_quote (quoted products)
    ├──► sn_sales_order (ordered products)
```

### CMDB Integration

| Sales Table | Maps to CMDB Table | Relationship |
|-------------|-------------------|--------------|
| `sn_sales_product` | `cmdb_ci` | Extends |
| `sn_sales_contact` | `sys_user` | Extends |
| `sn_sales_account` | Standalone | Standalone (not CI) |

---

## Integrations

| Integration | Direction | Purpose | Protocol |
|-------------|-----------|---------|----------|
| Email | Inbound/Outbound | Create leads from email, send quotes | Email/SMTP |
| ERP | Outbound | Push orders to ERP (SAP, Oracle, NetSuite) | REST/SOAP |
| Accounting | Outbound | Push invoices to accounting system | REST/SFTP |
| Marketing Automation | Inbound | Import leads from Marketo/HubSpot | REST/API |
| CRM Data Enrichment | Outbound | Enrich leads with company data | REST API |
| E-signature | Outbound | Send quotes for signature | DocuSign/Docusign spoke |
| Payment Gateway | Outbound | Process payments on orders | Stripe/PayPal API |
| Calendar | Outbound | Sync meetings to calendar | iCal/Exchange |
| CSM | Outbound | Create CSM case from won opportunity | Internal |
| FSM | Outbound | Create work order from order | Internal |

---

## Key Fields

| Table | Field | Type | Why It Matters |
|-------|-------|------|----------------|
| `sn_sales_account` | `name` | String | Account name |
| `sn_sales_account` | `account_number` | String | External account ID |
| `sn_sales_account` | `industry` | Choice | Industry classification |
| `sn_sales_account` | `annual_revenue` | Currency | Account size for segmentation |
| `sn_sales_contact` | `first_name` | String | Contact first name |
| `sn_sales_contact` | `last_name` | String | Contact last name |
| `sn_sales_contact` | `email` | String | Primary contact email |
| `sn_sales_contact` | `account` | Reference | Which account this contact belongs to |
| `sn_sales_lead` | `company` | String | Lead company name |
| `sn_sales_lead` | `status` | Choice | New → Contacted → Qualified → Unqualified |
| `sn_sales_lead` | `estimated_value` | Currency | Estimated deal value |
| `sn_sales_opportunity` | `name` | String | Opportunity name |
| `sn_sales_opportunity` | `account` | Reference | Which account this opportunity belongs to |
| `sn_sales_opportunity` | `stage` | Choice | Prospecting → Qualification → Proposal → Negotiation → Closed Won/Lost |
| `sn_sales_opportunity` | `amount` | Currency | Expected deal value |
| `sn_sales_opportunity` | `expected_close_date` | Date | Expected close date |
| `sn_sales_opportunity` | `source_lead` | Reference | Lead that created this opportunity |
| `sn_sales_quote` | `opportunity` | Reference | Which opportunity this quote belongs to |
| `sn_sales_quote` | `valid_until` | Date | Quote expiration date |
| `sn_sales_quote` | `total_amount` | Currency | Total quote amount |
| `sn_sales_quote` | `quote_status` | Choice | Draft → Sent → Accepted → Rejected → Expired |
| `sn_sales_order` | `quote` | Reference | Quote this order is based on |
| `sn_sales_order` | `order_status` | Choice | Draft → Confirmed → Fulfilled → Cancelled |
| `sn_sales_product` | `sku` | String | Stock keeping unit |
| `sn_sales_product` | `list_price` | Currency | Standard list price |

---

## Integrations — OAuth 2.0 & Webhooks for Sales CRM

Sales CRM tables (`sn_sales_opportunity`, `sn_sales_quote`, `sn_sales_order`, `sn_sales_account`, `sn_sales_contact`) all extend `task` and are accessible via the ServiceNow Table API (`/api/now/table/...`). External systems can read/write Sales CRM data using OAuth 2.0, and Sales CRM can push events to external systems via webhooks.

### OAuth 2.0 — Let an external system call Sales CRM APIs

Use this when an external system (e.g., a CPQ tool, e-commerce site, or analytics platform) needs to read or write Sales CRM records directly.

**Setup steps:**

| Step | Where | Action |
|------|-------|--------|
| **1. Activate OAuth plugin** | System Definition > Plugins | Ensure "OAuth 2.0" is active (`com.snc.platform.security.oauth.is.active = true`) |
| **2. Register the OAuth application** | System OAuth > Application Registry > New | Select "Create an OAuth API endpoint for external clients"; record the auto-generated Client ID and Client Secret |
| **3. Configure grant type** | Application Registry record | Set Default Grant Type to `Client Credentials` (for server-to-server) or `Authorization Code` (for user-facing apps) |
| **4. Assign an OAuth user** | Application Registry > OAuth Application User | Pick or create an active ServiceNow user (e.g., `rest_sales_api`) with `web_service_access_only = true` and appropriate roles on Sales CRM tables |
| **5. Request an access token** | External system (cURL/Postman/code) | POST to `https://<instance>.service-now.com/oauth_token.do` with `grant_type=client_credentials`, `client_id`, `client_secret` |
| **6. Call Sales CRM APIs** | External system | Use `Authorization: Bearer <access_token>` on requests to `https://<instance>.service-now.com/api/now/table/sn_sales_opportunity` etc. |

**Token lifetimes:** Access tokens default to 1,800 seconds (30 minutes); refresh tokens to 8,640,000 seconds (100 days). Refresh before expiry or re-request.

**Scope:** Limit the OAuth application user to the tables it needs (e.g., `sn_sales_opportunity`, `sn_sales_quote`) rather than granting broad `web_service_admin`.

---

### Webhooks — Push Sales CRM events to external systems

Use this when Sales CRM is the source of truth and an external system needs to react instantly (e.g., push a Closed Won opportunity to an ERP, notify an accounting system of a new invoice, or trigger a provisioning flow).

**Outbound webhook — ServiceNow tells an external system:**

| Section | Where | What to configure |
|---------|-------|-------------------|
| **External listener** | The external system | Public HTTPS endpoint accepting `POST` with JSON body; note the URL and any required secret/token |
| **Authentication** | System Definition > Secrets | Store the webhook bearer token/secret here; do not hard-code in flows |
| **Flow** | Flow Designer | Record-based flow on `sn_sales_opportunity`, `sn_sales_quote`, or `sn_sales_order`; build JSON payload from record fields; `POST` to the external URL with Bearer auth header |
| **Trigger** | Flow Designer | Event that fires the webhook — e.g., opportunity stage = `Closed Won`, quote status = `Sent`, order status = `Confirmed` |

**Example:** A Flow Designer flow on `sn_sales_order` fires on update. When `order_status` changes to `Confirmed`, it POSTs `{order_number, account, total_amount, expected_fulfillment_date, sys_id}` to the ERP webhook URL with a Bearer token from Secrets.

**Inbound webhook — external system tells Sales CRM:**

| Section | Where | What to configure |
|---------|-------|-------------------|
| **Inbound REST API** | System Web Services > Scripted REST APIs | Create a Scripted REST API with base path; add a `POST` resource whose script reads `request.body.dataString` and writes to the target Sales CRM table |
| **Webhook registration (external)** | The external system | Point its webhook URL at your Scripted REST API endpoint (`https://<instance>/api/snc/<api_id>/<resource_path>`); subscribe to relevant events |
| **Authentication** | Scripted REST API resource | Set auth type (None with secret validation in script, Basic, or OAuth); validate the incoming secret |
| **Target logic** | The resource script | Parse payload, map fields to `sn_sales_opportunity`, `sn_sales_quote`, etc.; apply business rules for stage transitions and SLA start |

**Rule:** Tie the webhook to the *event* (stage change, status change), not just the table. Send just enough payload for the receiver to act (record sys_id + changed fields).

---

### RESTMessageV2 vs IntegrationHub Spoke for Sales CRM

When Sales CRM needs to call external systems (e.g., push an order to ERP, send a quote to an e-signature service, enrich a lead with company data):

| | **RESTMessageV2** | **IntegrationHub REST Spoke** |
|---|-------------------|-------------------------------|
| **What it is** | Server-side API (`sn_ws.RESTMessageV2`) called from scripts | Low-code IntegrationHub spoke for REST-based integrations |
| **Best for** | Custom logic in Business Rules, Script Includes, one-off callouts | Reusable integration flows, Flow Designer, operations-team maintenance |
| **Auth** | Set on REST Message record (Basic, Bearer, OAuth, API Key) | Set on Spoke connection configuration |
| **Sales CRM use case** | Business Rule that POSTs opportunity data to an external pricing engine on insert | Flow that pulls invoice data from accounting system and updates `sn_sales_order` |

---

## Common Mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| Creating opportunities without accounts | No entitlement/SLA context | Always populate account |
| Not setting expected close date | Pipeline reports are inaccurate | Always set expected close date |
| Skipping lead qualification | Opportunities created from junk leads | Qualify leads before converting |
| One opportunity for multiple products | Can't track per-product revenue | Create separate opportunities or use quote lines |
| Not updating stage | Pipeline is stale and inaccurate | Update stage as deal progresses |
| Creating quotes without valid_until | Quotes never expire | Always set valid_until date |
| Testing portal as admin | Can't see customer experience | Test as actual sales rep/customer |

---

## Lab: Create Your First Sales Opportunity

1. **Navigate** to All > Sales > Opportunities > All
2. **Click New** and fill:
   - Name: "Acme Corp - Enterprise License Renewal"
   - Account: Select existing account (or create one first)
   - Contact: Select contact under that account
   - Stage: Prospecting
   - Amount: 50000
   - Expected Close Date: 30 days from today
   - Source Lead: (leave blank or select existing lead)
   - Short Description: Renew enterprise license for 500 users
3. **Submit** and note the opportunity number
4. **Open** the opportunity → change Stage to "Qualification"
5. **Create** a Quote under the opportunity:
   - Valid Until: 30 days from today
   - Total Amount: 50000
   - Quote Status: Draft
   - Add quote lines for products
6. **Change** quote status to "Sent"
7. **Change** quote status to "Accepted"
8. **Create** an Order from the accepted quote:
   - Order Status: Confirmed
   - Order Date: Today
   - Total Amount: 50000
9. **Change** opportunity stage to "Closed Won"
10. **Verify** in Related Lists: Quotes, Orders, Contacts, Activities

---

## Goals, Benefits & Key Metrics

Sales CRM is measured on pipeline health, deal velocity, and revenue predictability. Below are the typical business goals, the benefits Sales CRM delivers toward them, and the KPIs used to track progress — with example values drawn from mature Sales & Order Management deployments.

| Business Goal | Benefit Sales CRM Provides | Key Metric | Example Target Value |
|---------------|---------------------------|------------|----------------------|
| Win more deals | Single system of record from lead to order; full history at every stage | **Win Rate** (closed_won ÷ total closed opportunities) | 35–45% |
| Grow pipeline value | All open opportunities visible in one forecast; no orphaned deals | **Pipeline Value** (sum of open opportunity amounts) | $12M (target), tracked monthly |
| Close faster | Stage progression tracked end-to-end; no deals stuck in limbo | **Sales Cycle Length** (create date → close date, days) | 45 days (down from 70) |
| Convert more leads | Automated qualification + auto-create opportunity from qualified leads | **Lead Conversion Rate** (qualified leads ÷ total leads) | 25–35% |
| Hit revenue quota | Real-time quota attainment per rep visible on the Sales Dashboard | **Quota Attainment** (closed_won YTD ÷ quota YTD) | 95%+ team attainment |
| Larger deals | Cross-sell/upsell via quote lines and product offerings | **Average Deal Size** (closed_won amount ÷ closed_won count) | $42K |
| Accurate forecasting | Stage-weighted forecast; expected close dates enforced | **Forecast Accuracy** (actual close vs forecast within ±10%) | 80%+ |
| Efficient quoting | Quote templates + pricing rules; no manual price entry | **Quote Acceptance Rate** (accepted quotes ÷ sent quotes) | 60%+ |
| Rep productivity | Fewer manual tasks; one system, not five | **Opportunities per Rep / Month** | 8–12 |
| Quote-to-cash integrity | Accepted quote auto-creates an order; no orphaned revenue | **Quote→Order Conversion** (orders ÷ accepted quotes) | 95%+ |

**How to measure in ServiceNow:** Build a Sales Dashboard on `sn_sales_opportunity` grouped by stage, with a forecast panel using `expected_close_date` quarter buckets. Track win rate via a Report on `stage = closed_won` vs `stage = closed_lost`. Enable the OOTB Sales Dashboard (All > Sales > Dashboards) as the starting point.

---

## Core Concept Diagrams

### Diagram 1: Lead → Opportunity → Quote → Order (State Machine)

```mermaid
stateDiagram-v2
    [ star ] --> Lead_New
    Lead_New --> Lead_Contacted
    Lead_Contacted --> Lead_Qualified
    Lead_Qualified --> Lead_Unqualified
    Lead_Qualified --> Opp_Prospecting
    Lead_Unqualified --> [ star ]

    Opp_Prospecting --> Opp_Qualification
    Opp_Qualification --> Opp_Proposal
    Opp_Proposal --> Opp_Negotiation
    Opp_Negotiation --> Opp_Closed_Won
    Opp_Negotiation --> Opp_Closed_Lost
    Opp_Closed_Won --> Quote_Draft
    Opp_Closed_Lost --> [ star ]

    Quote_Draft --> Quote_Sent
    Quote_Sent --> Quote_Accepted
    Quote_Sent --> Quote_Rejected
    Quote_Sent --> Quote_Expired
    Quote_Accepted --> Order_Draft
    Order_Draft --> Order_Confirmed
    Order_Confirmed --> Order_Fulfilled
    Order_Confirmed --> Order_Cancelled

    Lead_New : Lead created
    Lead_Contacted : Outreach
    Lead_Qualified : Qualified
    Lead_Unqualified : Not a fit
    Opp_Prospecting : Opportunity auto-created
    Opp_Qualification : Deal qualified
    Opp_Proposal : Proposal sent
    Opp_Negotiation : Terms discussed
    Opp_Closed_Won : Deal signed
    Opp_Closed_Lost : Deal lost
    Quote_Draft : Quote drafted
    Quote_Sent : Quote submitted
    Quote_Accepted : Customer accepts
    Quote_Rejected : Customer rejects
    Quote_Expired : Valid until passed
    Order_Draft : Order created
    Order_Confirmed : Confirmed
    Order_Fulfilled : Fulfilled
    Order_Cancelled : Cancelled
```

### Diagram 2: Account → Contact → Lead → Opportunity (Data Hierarchy)

```mermaid
graph TD
    A[sn_sales_account less br or  more Customer  or  B2B account] --> C[sn_sales_contact less br or  more Individual at account]
    A --> O[sn_sales_opportunity less br or  more Deal at account]
    C --> O

    L[sn_sales_lead less br or  more Prospect] --> O2[sn_sales_opportunity less br or  more from qualified lead]
    O --> Q[sn_sales_quote less br or  more Quotes on opportunity]
    Q --> OR[sn_sales_order less br or  more Order from accepted quote]
    Q --> QL[sn_sales_quote_line less br or  more Line items  or  products]

    P[sn_sales_product less br or  more Catalog item] --> QL
    P --> OR2[sn_sales_order_line less br or  more Ordered product lines]

    style A fill:#e3f2fd,color:#000
    style O fill:#fff3e0,color:#000
    style Q fill:#f3e5f5,color:#000
    style OR fill:#ffebee,color:#000
```

### Diagram 3: Sales Pipeline Stages (Weighted Forecast)

```mermaid
graph LR
    P1[Prospecting 1 dot 2M] --> P2[Qualification 2 dot 4M]
    P2 --> P3[Proposal 1 dot 8M]
    P3 --> P4[Negotiation 0 dot 9M]
    P4 --> W[Closed Won 0 dot 6M]
    P4 --> L2[Closed Lost 0 dot 3M]

    style P1 fill:#c8e6c9,color:#000
    style P2 fill:#fff9c4,color:#000
    style P3 fill:#ffecb3,color:#000
    style P4 fill:#ffccbc,color:#000
    style W fill:#a5d6a7,color:#000
    style L2 fill:#ef9a9a,color:#000
```

### Diagram 4: Quote → Order → Service (Quote-to-Cash-to-Service Loop)

```mermaid
graph LR
    Opp[Opportunity] --> Quote[Quote or CPQ]
    Quote -->|Accepted| Order[Sales Order]
    Order -->|Fulfillment| Fulfill[Order Tasks]
    Fulfill -->|Delivered| Service[CSM or FSM Case]
    Service -->|Renewal| Opp

    subgraph External_Systems [External Systems]
        ERP[ERP colon  SAP or NetSuite]
        Acct[Accounting colon  Invoices]
    end

    Order -->|Push| ERP
    Order -->|Push| Acct

    style Quote fill:#e1f5e1,color:#000
    style Order fill:#fce4ec,color:#000
```

### Diagram 5: Account → Opportunity → Quote → Order (Account-to-Order Flow)

```mermaid
flowchart LR
    A[sn_sales_account less br or  more Customer Account] --> B[sn_sales_opportunity less br or  more Sales Opportunity]
    B --> C[sn_sales_quote less br or  more Quote or CPQ]
    C --> D[sn_sales_order less br or  more Sales Order]
    D --> E[sn_sales_order_line less br or  more Order Lines]

    A -->|has primary contact| L[sn_sales_contact less br or  more Contact]
    L -->|influences| B

    B -->|generates| C
    C -->|converts to| D
    D -->|contains| E

    style A fill:#e3f2fd,color:#000
    style B fill:#fff3e0,color:#000
    style C fill:#f3e5f5,color:#000
    style D fill:#ffebee,color:#000
    style E fill:#e8f5e9,color:#000
    style L fill:#f1f8e9,color:#000
```

### Diagram 6: Case Management Lifecycle

```mermaid
stateDiagram-v2
    [ star ] --> New
    New --> Assigned
    Assigned --> In_Progress
    In_Progress --> Waiting_on_Customer
    Waiting_on_Customer --> In_Progress
    In_Progress --> Resolved
    Resolved --> Closed
    Resolved --> Reopened
    Reopened --> In_Progress
    Closed --> [ star ]

    New : Created
    Assigned : Assigned to agent
    In_Progress : Work in progress
    Waiting_on_Customer : Awaiting customer response
    Resolved : Issue fixed
    Closed : Confirmed by customer
    Reopened : Issue recurred
```

## SLAs, Dashboards & Workspaces

### SLA Support

Sales CRM uses `task_sla` on opportunity, quote, and order records (all extend `task`), enabling time-bound commitments on the sales lifecycle.

| SLA Area | What It Tracks | Typical Target |
|----------|---------------|----------------|
| Opportunity response | Time from creation to first stage change | < 24 hours |
| Quote turnaround | Time from quote creation to `Sent` | < 2 business days |
| Quote validity | Days until `valid_until` expires | 30 days (configurable) |
| Order fulfillment | Time from `Confirmed` to `Fulfilled` | Per fulfillment SLA (ties to FSM) |

**How to use `task_sla`:**
- Attach SLA definitions to `sn_sales_opportunity` (e.g., stage-based: Prospecting → Qualification within 7 days)
- Track breach risk via `stage`, `has_breached`, and `business_duration` fields
- Escalate when an opportunity stalls past its threshold using SLA business rules
- Quote SLAs can trigger reminders as `valid_until` approaches

**Note:** SLAs are inherited from the core `task` table — opportunities, quotes, and orders all support them because they extend `task`. Configure in **SLAs > Definitions** (All > SLAs > Definitions).

### Out-of-Box Dashboards

| Dashboard | Purpose | Where to Find It |
|-----------|---------|------------------|
| **Sales Dashboard** | Pipeline health: open opportunities by stage, quota attainment, win rate, average deal size | All > Sales > Dashboards > Sales Dashboard |
| **Pipeline Dashboard** | Stage-weighted forecast, deal flow, and sales cycle length trends | All > Sales > Dashboards > Pipeline |
| **Forecast Dashboard** | Quarterly/monthly forecast accuracy vs. actual close | All > Sales > Dashboards > Forecast |
| **Quota Attainment Dashboard** | Per-rep quota achievement YTD, team attainment rate | All > Sales > Dashboards > Quota Attainment |

**Key metrics surfaced OOTB:** pipeline value by stage, win rate, lead conversion rate, quote acceptance rate, average deal size, sales cycle length, quota attainment, forecast accuracy.

### Out-of-Box Workspaces

| Workspace | Purpose | Path |
|-----------|---------|------|
| **Sales Workspace** | Central hub for sales reps: leads, opportunities, quotes, and orders in one console | All > Sales > Sales Workspace |

**Breadcrumb path:** `All > Sales > Sales Workspace`. The Sales Workspace surfaces relevant lists (My Opportunities, My Leads, My Quotes), forecast summaries, and quick-create actions for accounts, contacts, leads, and opportunities.

---

## Quiz

1. What field determines which sales workflow fires?
2. What is the difference between an account and a contact in Sales CRM?
3. What happens if entitlement is missing on a case? (CSM comparison)
4. What table stores customer accounts?
5. How does Sales CRM differ from CSM?


## 📺 Visual & Video Guides

### Comprehensive Overview: Sales and Order Management
<div style="text-align: center; margin: 1.5rem 0;">
  <iframe width="560" height="315" src="https://www.youtube.com/embed/zCCbYr15dG8" title="Sales and Order Management Overview" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

### Getting Started Webinar
<div style="text-align: center; margin: 1.5rem 0;">
  <iframe width="560" height="315" src="https://www.youtube.com/embed/zCCbYr15dG8" title="Getting Started Webinar" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

### Detailed Demo: Lead to Order
<div style="text-align: center; margin: 1.5rem 0;">
  <iframe width="560" height="315" src="https://www.youtube.com/embed/zCCbYr15dG8" title="Lead to Order Demo" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

**Fallback links (if embeds are blocked):**
- [Comprehensive Overview](https://www.youtube.com/watch?v=zCCbYr15dG8)
- [Getting Started Webinar](https://www.youtube.com/watch?v=zCCbYr15dG8)
- [Detailed Demo: Lead to Order](https://www.youtube.com/watch?v=zCCbYr15dG8)

## 🗺️ Conceptual Flow (Lead-to-Cash) {#conceptual-flow-lead-to-cash}

```mermaid
graph LR
    Lead[Lead] --> Opp[Opportunity]
    Opp --> Quote[Quote or CPQ]
    Quote --> Order[Order]
    Order --> Service[CSM or FSM Service]
    Service --> Lead

    style Lead fill:#dfd
    style Order fill:#fdd
```

---

## 🎓 Official Learning Resources {#official-learning-resources}

To avoid unofficial or outdated content, always use these validated official ServiceNow sources:

### 📺 Verified Videos & Playlists {#verified-videos-playlists}

### Quick Start Guide
For those new to the module, we recommend starting with this official overview:
<div style="text-align: center; margin: 1.5rem 0;">
  <iframe width="560" height="315" src="https://www.youtube.com/embed/zCCbYr15dG8" title="Sales CRM Beginner Overview" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>
Fallback link: [Sales CRM Official Overview](https://www.youtube.com/watch?v=zCCbYr15dG8)


- [Getting Started with Sales & Order Management](https://www.youtube.com/watch?v=zCCbYr15dG8)
- [38th Release – 38 Features in 38 Minutes!! Zurich](https://www.youtube.com/watch?v=YIDLs6UoeUA)
- [Search (Community)](https://www.youtube.com/@ServiceNowCommunity/search?query=Sales%20and%20Order%20Management)
- [Search (Docs)](https://www.youtube.com/@ServiceNowDocs/search?query=Order%20Management)

### The Authoritative Path
1. **Now Learning (Structured Training)**
   - The only official source for certification paths and structured video courses.
   - [Go to Now Learning Portal](https://nowlearning.com/) → Search for "Sales CRM / Order Management"
   
2. **Product Documentation (Technical Reference)**
   - The definitive source for every table, field, and OOB behavior.
   - [ServiceNow Product Documentation](https://docs.servicenow.com/) → Search for "Sales CRM / Order Management"

## 💡 Memory Aids & Mnemonics {#memory-aids-mnemonics}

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

## Related Guides

- [CSM guide](../../csm/csm-guide/)
- [FSM guide](../../fsm/fsm-guide/)
- [HAM guide](../../ham/ham-guide/)
- [CMDB guide](../../cmdb/cmdb-guide/)
- [Sales CRM getting-started](../../../../getting-started/sales-crm/)

---

## Further learning:

Capabilities this guide does not cover in depth. Bullet points first; the deep dives are added below as they are researched.

- **Sales CRM workspaces** — account/contact/opportunity/quote surfaces in Configurable Workspace.
- **Sales dashboards** — pipeline coverage, stage ageing, win rate and forecast accuracy; forecast accuracy is the one that exposes a broken process.
- **Playbooks** — guided selling stages with required fields and next-best-action, instead of relying on rep discipline.
- **Quote and order management** — product catalog, pricing, approvals; ties into CPQ where licensed.
- **Email/calendar integrations** — Outlook/Gmail sync so activity capture does not depend on manual logging.
- **CRM data model** — account vs customer vs consumer, and how Sales CRM relates to CSM (they share the customer tables, which is the main reason to run both on one platform).
- **Forecasting and territories** — quota, territory and forecast category configuration.
- **Integration with ERP/finance** — closed-won to order/invoice handoff; usually the boundary where CRM stops and ERP starts.

- **Verify in your instance**: most items above are plugin-gated (e.g. `com.snc.`) or release-specific; check *All › System Applications › All Available Applications* before relying on one.
