# Order Management Hub Feature Specifications

Reviewed: 2026-06-07

This folder contains the build-ready feature specifications for the Order Management Hub app in Suite 02 BSS Commercial. Each specification defines concrete product order/decomposition/jeopardy/fallout context lifecycle behavior, personas and decision rights, use cases, workflow controls, Given/When/Then acceptance criteria, TMF API fit, extension notes, integrations, NFRs, compliance controls, observability, and definition of done.

Parent app: [Order Management Hub App](../README.md)

## Suite 02 Domain Lenses

- Primary journey coverage: product order capture through decomposition, orchestration, jeopardy, fallout, amendment, cancellation, rollback, and order-to-activate BSS handoff.
- BSS lens: order-to-activate BSS handoff, MACD dependency control, bulk enterprise project order control, and order-to-bill reconciliation.
- Data boundary: Order Management Hub owns product order lifecycle, product order item state, commercial decomposition plan, order jeopardy, fallout, amendment, cancellation, rollback, and order closure evidence while fulfillment owns service/resource execution.
- Integration handoffs: Sales CPQ, Customer And Party 360, Product And Offer Studio, OSS Fulfillment, Service Order, Resource Order, Field Work, Inventory, Billing, Care communications, partner platforms, assurance, and data/reconciliation platforms.
- Compliance focus: customer order evidence, contract acceptance, cancellation/cooling-off rights, regulated number/portability evidence where applicable, accessibility of customer status, retention, data masking, tenant isolation, and data residency.

## Feature Specification Index

| Feature specification | Commercial outcome | API basis | Evidence and control focus |
| --- | --- | --- | --- |
| [MACD Decomposition And Dependency Graph](macd-decomposition-and-dependency-graph.md) | Represent MACD actions and their dependencies across existing product inventory, service inventory, resource assignments, appointments, shipments, and billing actions. | TMF622, TMF637, TMF638, TMF639, TMF641, TMF652 | MACD Decomposition And Dependency Graph must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for order-to-activate BSS handoff, MACD dependency control, bulk enterprise project order control, and order-to-bill reconciliation. |
| [Order Amendment Cancellation And Rollback](order-amendment-cancellation-and-rollback.md) | Control in-flight order amendments, cancellations, holds, resumes, rollback, and compensation across product, service, resource, field, partner, and billing work. | TMF622, TMF641, TMF652, TMF646, TMF681 | Order Amendment Cancellation And Rollback must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for order-to-activate BSS handoff, MACD dependency control, bulk enterprise project order control, and order-to-bill reconciliation. |
| [Order Decomposition](order-decomposition.md) | Convert product order lines into service orders, resource orders, work orders, shipments, activation tasks, partner tasks, and billing actions using catalog realization rules. | TMF622, TMF641, TMF652, TMF701 | Order Decomposition must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for order-to-activate BSS handoff, MACD dependency control, bulk enterprise project order control, and order-to-bill reconciliation. |
| [Order Fallout And Exception](order-fallout-and-exception.md) | Detect validation, inventory, capacity, activation, billing, appointment, shipping, and partner failures. Provide queues for resolution, reassignment, cancellation, amendment, retry, and root-cause analytics. | TMF622, TMF621 | Order Fallout And Exception must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for order-to-activate BSS handoff, MACD dependency control, bulk enterprise project order control, and order-to-bill reconciliation. |
| [Order Orchestration And Jeopardy](order-orchestration-and-jeopardy.md) | Track dependencies, SLA, due dates, milestones, parallel steps, holds, retries, escalations, status, customer communications, and operational dashboards. | TMF622, TMF701 | Order Orchestration And Jeopardy must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for order-to-activate BSS handoff, MACD dependency control, bulk enterprise project order control, and order-to-bill reconciliation. |
| [Order Reconciliation Promise Date And Bulk Projects](order-reconciliation-promise-date-and-bulk-projects.md) | Manage customer promise dates, order-to-bill/inventory reconciliation, number porting, and bulk enterprise project-order execution. | TMF622, TMF678, TMF637, TMF638, TMF639, TMF681 | Order Reconciliation Promise Date And Bulk Projects must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for order-to-activate BSS handoff, MACD dependency control, bulk enterprise project order control, and order-to-bill reconciliation. |
| [Product Order Capture](product-order-capture.md) | Create and manage add, modify, disconnect, suspend, resume, transfer, relocation, renewal, number port-in, number port-out, SIM/eSIM swap, ownership transfer, and cancellation actions from all channels. Validate commercial, identity, risk, serviceability, regulatory, and operational context. | TMF622 | Product Order Capture must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for order-to-activate BSS handoff, MACD dependency control, bulk enterprise project order control, and order-to-bill reconciliation. |

## Implementation Guardrails

- Keep app-owned writes inside the app boundary; other apps use APIs, events, governed projections, workflow tasks, or certified data products.
- Preserve the TMF API references already identified in each feature file and label any non-TMF extension API explicitly.
- Validate customer/account reference, catalog offering version, quote/cart snapshot, product inventory dependency, appointment, serviceability, credit/fraud hold, partner task, billing action, fulfillment readiness, and order amendment rules before accepting work that affects product order/decomposition/jeopardy/fallout context state.
- Record source channel, actor, tenant/market, related entity references, policy decision, before/after values, correlation ID, and evidence links for every material product order/decomposition/jeopardy/fallout context change.
- Route unresolved sales, customer, catalog, fulfillment, field, inventory, billing, care, partner, assurance, and data dependencies to visible queues with owner, severity, due date, retry/rollback/compensation path, and customer/revenue/compliance impact.
- Enforce customer order evidence, contract acceptance, cancellation/cooling-off rights, regulated number/portability evidence where applicable, accessibility of customer status, retention, data masking, tenant isolation, and data residency in UI, API, event, dashboard, export, and evidence-retrieval paths.

## Definition Of Feature Completion

A feature specification in this folder is implementation-ready only when product, architecture, QA, operations, data, security, and compliance owners can trace the feature from persona decision rights through API/event contracts, negative scenarios, NFRs, observability, evidence retention, and cross-app handoff closure.

## Feature Detail Review Alignment (2026-06-14)

Source: [Suite Feature Detail Review](../../feature-detail-review.md) and [Critical Feature Review Enhancements](../modules-and-features.md#critical-feature-review-enhancements-2026-06-14).

The 2026-06-14 review upgrades this app feature set with required scope: product order intake, decomposition, orchestration, jeopardy, fallout, amendment, cancellation, rollback, and OSS handoff.

Apply this scope when refining the feature specifications in this folder:

- Add or update epics, stories, UI workbenches, APIs, events, app-owned data fields, DDL gaps, test cases, observability, runbooks, and definition-of-done evidence for the review scope.
- Preserve the app data ownership boundary. Cross-app access must use APIs, events, workflow tasks, governed projections, or certified data products rather than direct database sharing.
- If this scope needs technology beyond Angular, Spring Boot, PostgreSQL, and PrimeNG, offer open-source options with pros, cons, and a recommendation before implementation.
