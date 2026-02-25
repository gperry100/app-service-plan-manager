# App Service Plan Manager — ADO-Ready Backlog

## Document metadata
- **Product**: App Service Plan Manager
- **Prepared for**: Azure DevOps import / refinement
- **Scope**: P0 (must), P1 (should), P2 (could)
- **Primary entities**: App Service Plan, Logic App Standard application, Reservation, Density Rule

---

## Epic E1 — Inventory & Visibility

### Feature F1.1 — Discover and list App Service Plans
**Priority**: P0

#### User Story US1.1.1
As a **Viewer**, I want to **see all App Service Plans across selected subscriptions/environments** so that I can **understand available hosting capacity**.

**Acceptance Criteria**
- Given one or more subscriptions are selected, when data is refreshed, then the plan list contains discovered App Service Plans for the selected scope.
- Given the plans list is loaded, when I apply filters by subscription/environment/region/resource group/tag/SKU, then only matching plans are shown.
- Given Azure APIs are partially unavailable, when list rendering occurs, then the UI indicates partial data and last successful refresh time.

#### User Story US1.1.2
As a **Viewer**, I want to **quickly find plans with metadata** so that I can **triage ownership and placement decisions**.

**Acceptance Criteria**
- Plan rows include: name, resource group, region, SKU, tags, created date (if available), status.
- Filter state is reflected in URL query parameters for shareable views.

---

### Feature F1.2 — Discover and list Logic App Standard applications
**Priority**: P0

#### User Story US1.2.1
As a **Viewer**, I want to **see all Logic Apps Standard and their hosting plans** so that I can **understand application-to-plan mapping**.

**Acceptance Criteria**
- App list includes: app name, resource group, region, hosting plan, plan SKU, status, last deployment time (if available), owner tag (if present).
- Apps with missing hosting plan linkage are shown under an “Unassigned/Unknown” grouping.

---

### Feature F1.3 — Plan detail view
**Priority**: P0

#### User Story US1.3.1
As a **Viewer**, I want to **open a plan detail page** so that I can **inspect deployed apps, reservations, and risk**.

**Acceptance Criteria**
- Plan detail shows: deployed apps, active reservations, density metric, risk status, thresholds in effect.
- Page includes quick actions surfaced by role (e.g., create reservation for Planner/above).

---

### Feature F1.4 — Application detail view
**Priority**: P0

#### User Story US1.4.1
As a **Viewer**, I want to **open an application detail page** so that I can **inspect hosting and deployment metadata**.

**Acceptance Criteria**
- App detail shows hosting plan, app metadata, deployment status, and deep links to Azure Portal resources.

---

## Epic E2 — Density Monitoring & Risk

### Feature F2.1 — Density calculation
**Priority**: P0

#### User Story US2.1.1
As a **Viewer**, I want **density calculated consistently** so that I can **compare plans fairly**.

**Acceptance Criteria**
- Density count = deployed apps + active reservations.
- Density is shown in both plan list and plan detail.
- Calculation timestamp is displayed.

---

### Feature F2.2 — Risk state classification
**Priority**: P0

#### User Story US2.2.1
As a **Viewer**, I want **plans labeled as Normal/Warning/Critical** so that I can **identify capacity risks quickly**.

**Acceptance Criteria**
- Risk state uses SKU-specific thresholds.
- Threshold values are visible in UI where risk is displayed.
- Risk color indicators meet accessible contrast requirements.

---

### Feature F2.3 — Configurable density rules
**Priority**: P0

#### User Story US2.3.1
As an **Admin**, I want to **update thresholds per SKU at runtime** so that I can **adapt policy without redeploying**.

**Acceptance Criteria**
- Admin can edit max apps per plan, warning threshold, critical threshold, effective date, and source.
- Changes are applied without application redeployment.
- Overrides require reason and are audit logged.

---

### Feature F2.4 — Risk view
**Priority**: P0

#### User Story US2.4.1
As a **Viewer**, I want a **risk-first view** so that I can **triage the most constrained plans first**.

**Acceptance Criteria**
- Default sorting order: Critical, Warning, Normal.
- Density percentage is visible for each plan.

---

## Epic E3 — Reservation Workflow

### Feature F3.1 — Create reservation
**Priority**: P0

#### User Story US3.1.1
As a **Planner**, I want to **reserve a slot for an upcoming app** so that I can **plan capacity before deployment**.

**Acceptance Criteria**
- Required fields: application name, environment, target plan, intended SKU, owner, expected go-live date.
- Form validates required fields and date format.

---

### Feature F3.2 — Capacity guardrails and override
**Priority**: P0

#### User Story US3.2.1
As a **Planner**, I want **guardrails when creating reservations** so that I can **avoid over-committing plans**.

**Acceptance Criteria**
- Reservation is blocked if resulting density exceeds Critical threshold.
- Authorized override allows continuation only when reason + approver identity are provided.
- Blocked/overridden actions are audit logged.

---

### Feature F3.3 — Reservation visibility in density
**Priority**: P0

#### User Story US3.3.1
As a **Viewer**, I want **reservations shown alongside deployments** so that I can **see committed vs active load**.

**Acceptance Criteria**
- Plan views clearly distinguish deployed apps and reserved items.
- Density calculations include active reservations.

---

### Feature F3.4 — Reservation lifecycle
**Priority**: P0

#### User Story US3.4.1
As a **Planner**, I want to **edit/cancel/fulfil reservations** so that plans reflect current intent.

**Acceptance Criteria**
- User can edit reservation metadata, cancel reservation, and mark fulfilled.
- Fulfilment supports linking reservation to a deployed app.
- Every state transition is audit logged with before/after.

---

## Epic E4 — On-Demand Plan Provisioning

### Feature F4.1 — Create plan request
**Priority**: P0

#### User Story US4.1.1
As an **Operator**, I want to **request new App Service Plans** so that I can **add hosting capacity when needed**.

**Acceptance Criteria**
- Required fields: plan name, SKU (WS1/WS2/WS3), region, resource group, tags.
- Request validates naming convention and mandatory fields.

---

### Feature F4.2 — Provisioning execution and tracking
**Priority**: P0

#### User Story US4.2.1
As an **Operator**, I want **status tracking for plan provisioning** so that I can **monitor and troubleshoot creation**.

**Acceptance Criteria**
- Provisioning states: Pending, In progress, Succeeded, Failed.
- Failed state includes surfaced error details.
- Provisioning path is executed through approved automation (ARM/Bicep/Terraform/Azure SDK).

---

### Feature F4.3 — Policy-based defaults
**Priority**: P0

#### User Story US4.3.1
As an **Admin**, I want **policy defaults enforced** so that all new plans follow governance standards.

**Acceptance Criteria**
- Configurable defaults: naming pattern, mandatory tags, allowed regions, allowed SKUs per environment.
- Form auto-populates defaults and rejects disallowed combinations.

---

## Epic E5 — Security, RBAC, Audit

### Feature F5.1 — Role-based access control
**Priority**: P0

#### User Story US5.1.1
As a **System Owner**, I want **role enforcement** so that users can only perform permitted actions.

**Acceptance Criteria**
- Roles supported: Viewer (read-only), Planner (reservations), Operator (plan creation), Admin (rules/policy).
- Unauthorized actions are blocked and return clear user messaging.

---

### Feature F5.2 — Audit logging
**Priority**: P0

#### User Story US5.2.1
As an **Auditor**, I want **immutable change logs** so that I can review who changed what and when.

**Acceptance Criteria**
- Logged events include create/update/cancel/override/provision request actions.
- Each record stores actor, action, timestamp, target entity, and before/after payload.

---

## Epic E6 — Recommendations & Balancing

### Feature F6.1 — Reservation target recommendations
**Priority**: P1

#### User Story US6.1.1
As a **Planner**, I want **recommended target plans** so that I can reserve capacity with lower risk.

**Acceptance Criteria**
- System returns top 3 recommended plans considering region, environment, and current risk.
- Recommendation rationale is displayed.

---

### Feature F6.2 — Underutilization view
**Priority**: P1

#### User Story US6.2.1
As a **Viewer**, I want to **identify underutilized plans** so that we can rebalance placement.

**Acceptance Criteria**
- View lists plans below configurable low-utilization threshold.
- Threshold is configurable by Admin.

---

## Epic E7 — Notifications & Reporting

### Feature F7.1 — Risk notifications
**Priority**: P1

#### User Story US7.1.1
As an **Owner**, I want **notifications when risk increases** so I can act quickly.

**Acceptance Criteria**
- Notifications support email and Teams webhook.
- Notification subscriptions are configurable per environment.

---

### Feature F7.2 — Weekly reporting
**Priority**: P1

#### User Story US7.2.1
As a **Manager**, I want **weekly density reports** so that I can review trends.

**Acceptance Criteria**
- Reports available by environment and region.
- Export supports CSV and dashboard summary.

---

## Epic E8 — Reconciliation & Data Hygiene

### Feature F8.1 — Reservation reconciliation
**Priority**: P1

#### User Story US8.1.1
As a **Planner**, I want **automatic reservation-to-deployment matching** so that stale reservations can be resolved.

**Acceptance Criteria**
- Matching supports name, tag, or resource id strategies.
- Proposed matches require user approval before fulfilment.

---

### Feature F8.2 — Drift and hygiene detection
**Priority**: P1

#### User Story US8.2.1
As an **Admin**, I want **hygiene issues flagged** so that metadata quality remains high.

**Acceptance Criteria**
- Hygiene view flags missing owner tags and similar drift conditions.
- Suggested remediation actions are displayed.

---

## Epic E9 — Cost/Performance Signals

### Feature F9.1 — Cost visibility
**Priority**: P2

#### User Story US9.1.1
As a **Viewer**, I want **cost trends per plan** so I can balance capacity and spend.

**Acceptance Criteria**
- Cost trend is displayed per plan over a configurable time window.

---

### Feature F9.2 — Runtime-informed density
**Priority**: P2

#### User Story US9.2.1
As an **Admin**, I want **runtime signal correlation** so density guidance can improve beyond simple counts.

**Acceptance Criteria**
- CPU/memory/throughput signals can be ingested where available.
- Risk scoring model includes optional runtime weighting.

---

## Epic E10 — Change Governance

### Feature F10.1 — Approvals for sensitive actions
**Priority**: P2

#### User Story US10.1.1
As a **Governance Lead**, I want **approval workflows** so high-impact changes are controlled.

**Acceptance Criteria**
- Density overrides and plan creation can require approval based on policy.
- Approval outcome and approver details are audit logged.

---

### Feature F10.2 — ITSM/ADO integration
**Priority**: P2

#### User Story US10.2.1
As an **Operator**, I want **automatic ticket creation** so governance records are consistent.

**Acceptance Criteria**
- Optional integration with ADO or ServiceNow can create linked tickets for configured events.

---

## Cross-cutting Non-Functional Requirements (NFR)

### NFR-1 Security
- Entra ID authentication required.
- Least privilege for all service principals and API permissions.
- Secure secret storage; no credentials in client-side code.

### NFR-2 Performance
- Plan list target: ≤3 seconds for up to 1,000 plans and 10,000 apps (excluding Azure API throttling).

### NFR-3 Reliability
- Graceful degradation under Azure API throttling.
- Retry strategy with user-visible partial-data indicators.

### NFR-4 Observability
- Structured logs, correlation IDs, audit logs, and health endpoint.

### NFR-5 Data Handling
- Configurable inventory cache interval (5–15 minutes default range).
- Manual refresh action for authorized users.

### NFR-6 Usability
- Fast filtering and saved views per user.
- Clear, accessible status colors.

---

## Suggested ADO Work Item Hierarchy
- **Epic**: E1..E10 above
- **Feature**: F*.* entries under each Epic
- **User Story**: US*.*.* entries with acceptance criteria
- **Tasks** (implementation):
  - API integration
  - UI components
  - RBAC policy wiring
  - Audit instrumentation
  - Automated tests

---

## Definition of Ready (DoR) — Story Level
A story is ready when:
- Scope is clear and testable.
- Dependencies (Azure APIs, permissions, policy inputs) are identified.
- Acceptance criteria and role are explicit.
- NFR impacts are assessed.

## Definition of Done (DoD) — Story Level
A story is done when:
- Acceptance criteria pass.
- Automated tests added/updated.
- Audit and authorization checks implemented where relevant.
- Documentation and release notes updated.
