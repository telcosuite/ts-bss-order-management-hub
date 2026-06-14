# Order Management Hub Modules And Features

Reviewed: 2026-06-06

This document expands each app module into feature-level planning guidance. It should be used to create epics, stories, API contracts, event contracts, screens, permissions, and test cases.

Source overview: [order-management-hub.md](../order-management-hub.md)

## App-Level Feature Principles

- Every feature must have an owning module and an owning app API.
- UI actions must call app APIs rather than writing directly to shared data stores.
- Cross-app reads should use APIs, subscribed events, governed projections, or data products.
- Each module should expose enough lifecycle state for operations, audit, automation, and customer/partner visibility.
- Feature design must include happy path, exception path, audit path, and reporting path.

## App Data Ownership Context

Owns product order, product order item state, commercial order milestones, decomposition plan, customer-visible status, order jeopardy, and order fallout records. Fulfillment execution state remains in OSS fulfillment apps.

## First Release Context

Deliver product order intake, validation, decomposition, status, and fallout queue. Add complex multi-party order orchestration, compensation, and in-flight flexibility after simple order flows work reliably.

## Module 1: Product Order Capture

Anchor: `product-order-capture`

### Capability Intent

Create and manage add, modify, disconnect, suspend, resume, transfer, relocation, renewal, number port-in, number port-out, SIM/eSIM swap, ownership transfer, and cancellation actions from all channels. Validate commercial, identity, risk, serviceability, regulatory, and operational context.

### Primary Personas Supported

- Order manager: monitors product order progress, jeopardy, and exceptions.
- Sales/care user: needs customer-visible order status and amendment options.
- Fulfillment coordinator: receives decomposed service/resource work.
- Billing operations user: validates billing actions and order-to-bill handoff.
- Partner operations user: monitors partner-delivered order components.

### Feature Backlog Candidates

- Create and manage add.
- Number port-in.
- Number port-out.
- SIM/eSIM swap.
- Ownership transfer.
- And cancellation actions from all channels.
- Validate commercial.
- Serviceability.
- And operational context.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for product order capture records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate product order capture changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for product order capture work. |
| API and event behavior | Expose command, query, and event contracts for product order capture so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Product Order Capture | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate product order capture state available through APIs |
| Handle Product Order Capture exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Product Order Capture performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF622](../../../../references/tmforum-open-apis/openapi-specs/TMF622_ProductOrder)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 2: Order Decomposition

Anchor: `order-decomposition`

### Capability Intent

Convert product order lines into service orders, resource orders, work orders, shipments, activation tasks, partner tasks, and billing actions using catalog realization rules.

### Primary Personas Supported

- Order manager: monitors product order progress, jeopardy, and exceptions.
- Sales/care user: needs customer-visible order status and amendment options.
- Fulfillment coordinator: receives decomposed service/resource work.
- Billing operations user: validates billing actions and order-to-bill handoff.
- Partner operations user: monitors partner-delivered order components.

### Feature Backlog Candidates

- Convert product order lines into service orders.
- Resource orders.
- Activation tasks.
- Partner tasks.
- And billing actions using catalog realization rules.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for order decomposition records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate order decomposition changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for order decomposition work. |
| API and event behavior | Expose command, query, and event contracts for order decomposition so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Order Decomposition | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate order decomposition state available through APIs |
| Handle Order Decomposition exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Order Decomposition performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF622](../../../../references/tmforum-open-apis/openapi-specs/TMF622_ProductOrder), [TMF641](../../../../references/tmforum-open-apis/openapi-specs/TMF641_ServiceOrder), [TMF652](../../../../references/tmforum-open-apis/openapi-specs/TMF652_ResourceOrderManagement), [TMF701](../../../../references/tmforum-open-apis/openapi-specs/TMF701_ProcessFlow)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 3: Order Orchestration And Jeopardy

Anchor: `order-orchestration-and-jeopardy`

### Capability Intent

Track dependencies, SLA, due dates, milestones, parallel steps, holds, retries, escalations, status, customer communications, and operational dashboards.

### Primary Personas Supported

- Order manager: monitors product order progress, jeopardy, and exceptions.
- Sales/care user: needs customer-visible order status and amendment options.
- Fulfillment coordinator: receives decomposed service/resource work.
- Billing operations user: validates billing actions and order-to-bill handoff.
- Partner operations user: monitors partner-delivered order components.

### Feature Backlog Candidates

- Track dependencies.
- Parallel steps.
- Customer communications.
- And operational dashboards.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for order orchestration and jeopardy records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate order orchestration and jeopardy changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for order orchestration and jeopardy work. |
| API and event behavior | Expose command, query, and event contracts for order orchestration and jeopardy so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Order Orchestration And Jeopardy | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate order orchestration and jeopardy state available through APIs |
| Handle Order Orchestration And Jeopardy exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Order Orchestration And Jeopardy performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF622](../../../../references/tmforum-open-apis/openapi-specs/TMF622_ProductOrder), [TMF701](../../../../references/tmforum-open-apis/openapi-specs/TMF701_ProcessFlow)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 4: Order Fallout And Exception

Anchor: `order-fallout-and-exception`

### Capability Intent

Detect validation, inventory, capacity, activation, billing, appointment, shipping, and partner failures. Provide queues for resolution, reassignment, cancellation, amendment, retry, and root-cause analytics.

### Primary Personas Supported

- Order manager: monitors product order progress, jeopardy, and exceptions.
- Sales/care user: needs customer-visible order status and amendment options.
- Fulfillment coordinator: receives decomposed service/resource work.
- Billing operations user: validates billing actions and order-to-bill handoff.
- Partner operations user: monitors partner-delivered order components.

### Feature Backlog Candidates

- Detect validation.
- And partner failures.
- Provide queues for resolution.
- Reassignment.
- Cancellation.
- And root-cause analytics.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for order fallout and exception records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate order fallout and exception changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for order fallout and exception work. |
| API and event behavior | Expose command, query, and event contracts for order fallout and exception so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Order Fallout And Exception | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate order fallout and exception state available through APIs |
| Handle Order Fallout And Exception exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Order Fallout And Exception performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF622](../../../../references/tmforum-open-apis/openapi-specs/TMF622_ProductOrder), [TMF621](../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Critical Feature Review Enhancements (2026-06-14)

### Critical Assessment

The baseline identifies the correct order modules, but the app needs stronger order-control behavior. It must be the commercial order master that manages submitted order state, decomposition intent, amendments, cancellations, customer promises, jeopardy, fallout, and OSS/billing handoffs with clear ownership.

### Enhancements To Add

| Enhancement | Modules | Implementation need |
| --- | --- | --- |
| Product order intake validation | Product Order Capture | Validate accepted quote/cart snapshot, customer/account state, offer version, agreement acceptance, risk decision, payment readiness, serviceability, and correlation IDs. |
| Decomposition workbench | Order Decomposition | Translate product order items into service/resource order intent, fulfillment dependencies, billing triggers, inventory references, appointment needs, and rollback rules. |
| Amendment and cancellation control | Product Order Capture; Order Orchestration And Jeopardy | Manage order change, cancel, suspend, resume, return, rollback, and compensation behavior with customer promise impact and downstream reversal tasks. |
| Jeopardy command center | Order Orchestration And Jeopardy | Detect missed milestones, stalled dependencies, appointment risk, OSS fallout, billing hold, customer-impacting delay, and owner escalation. |
| Fallout case board | Order Fallout And Exception | Classify fallout by commercial, catalog, serviceability, inventory, activation, billing, risk, partner, or customer data issue; assign owning app and resolution SLA. |
| Customer-visible status publisher | Order Orchestration And Jeopardy | Publish safe order status, reason, next action, promised date, delay communication, and closure events to care, self-care, and partner apps. |
| Billing and fulfillment handoff pack | Order Decomposition | Package order item, offer/price/term snapshot, billing trigger, service/resource order references, and completion evidence. |

### Required Screens

| Screen | Required behavior |
| --- | --- |
| Order control tower | Order volume, state, aging, jeopardy, fallout, owner, customer impact, and downstream dependency status. |
| Decomposition view | Product order items mapped to service/resource order intent, dependencies, billing triggers, and fulfillment status. |
| Jeopardy board | Milestone risk, breach reason, owner, recommended action, customer notification status, and escalation trail. |
| Fallout resolution workspace | Exception category, source payload, impacted entities, retry/compensation action, evidence, and closure reason. |

### Open-Source Decision Points

| Need | Candidate options | Decision prompt |
| --- | --- | --- |
| Workflow/process orchestration | Spring state machine/table-driven workflow; Flowable/Camunda Community; custom task model | Ask before adding a workflow engine; use one only if decomposition and task orchestration outgrow simple state management. |
| Order event streaming | PostgreSQL outbox; Kafka-compatible broker; RabbitMQ | Start with outbox; ask before adding a broker for high-volume order events. |
| Dependency visualization | PrimeNG tables/timeline; Angular CDK; graph library only if required | Add graph visualization only when table/timeline views cannot support operations. |

### API/Event/Data Additions

| Area | Additions |
| --- | --- |
| APIs | Product order validate/create, decomposition plan approve, amendment/cancel request, jeopardy update, fallout assign/resolve, customer status publish. |
| Events | `ProductOrderAccepted`, `OrderDecompositionReady`, `OrderJeopardyRaised`, `OrderFalloutCreated`, `OrderFalloutResolved`, `OrderCancelled`, `OrderCompleted`, `BillingTriggerReady`. |
| Data | Product order is mastered here; service/resource orders are referenced execution records owned by OSS fulfillment apps. |

### First Release Scope

Include order intake validation, decomposition plan, control tower, jeopardy board, fallout board, cancellation/amendment baseline, and customer-safe status events. Defer advanced orchestration engine adoption until real decomposition complexity proves it is needed.
