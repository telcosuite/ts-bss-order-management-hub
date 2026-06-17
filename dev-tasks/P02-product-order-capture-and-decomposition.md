# Order Management Hub P02 - Product Order Capture And Decomposition Development Tasks

Suite: BSS Commercial

App: Order Management Hub

App slug: `order-management-hub`

Implementation repository: `ts-bss-order-management-hub`

Phase: P02 - Product Order Capture And Decomposition

Phase file: `P02-product-order-capture-and-decomposition.md`

Phase rationale: Build the Product Order Capture, Order Decomposition capability cluster for Order Management Hub, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work.

Phase exit gate: Order Management Hub can execute the Product Order Capture, Order Decomposition workflows through UI, API, `order_management_hub` persistence, outbox events, audit evidence, and release tests.

Out of scope for this phase: Runtime bootstrap is in P01; unrelated feature clusters and post-launch operations remain in their own phases.

Source tracker: [development-task-tracker.md](development-task-tracker.md)

Repository strategy: [TelcoSuite Repository Strategy](../../../../repository-strategy.md)

## Phase Coverage

- [Product Order Capture](../features/product-order-capture.md)
- [Order Decomposition](../features/order-decomposition.md)

## Phase Tasks

### DT-02-order-management-hub-P02-T001: Build Product Order Capture API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P02 - Product Order Capture And Decomposition |
| Priority | P0 |
| Source evidence | [Product Order Capture](../features/product-order-capture.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../order-management-hub.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Product Order Capture |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/bsscommercial/ordermanagementhub/ProductOrderCaptureController.java`, `order_management_hub.product_order_capture`, `contracts/events/ProductOrderCaptureStateChangedEvent.json`, and `/api/02-bss-commercial/order-management-hub/v1/product-order-capture` |
| Dependencies | DT-02-order-management-hub-P01-T013 |
| Outputs | `ProductOrderCaptureController`, `ProductOrderCaptureService`, `order_management_hub.product_order_capture` migration, `ProductOrderCaptureStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/02-bss-commercial/order-management-hub/v1/product-order-capture` using TMF621, TMF622, TMF641, TMF652, TMF701, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Product Order Capture` state in `order_management_hub.product_order_capture` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `ProductOrderCaptureStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas authorized operator and objects product order capture; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/02-bss-commercial/order-management-hub/v1/product-order-capture`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `order_management_hub.product_order_capture.id`, and appends `ProductOrderCaptureStateChangedEvent` to `order_management_hub.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/02-bss-commercial/order-management-hub/v1/product-order-capture/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Product Order Capture` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `order_management_hub.product_order_capture` is required.

#### Definition Of Done

- `ProductOrderCaptureController`, service, repository, DTOs, validation, error model, and migration for `order_management_hub.product_order_capture` are committed under `ts-bss-order-management-hub`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/02-bss-commercial/order-management-hub/v1/product-order-capture`, `order_management_hub.product_order_capture`, and `ProductOrderCaptureStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/02-bss-commercial/order-management-hub/v1/product-order-capture` return `403` and write a denial audit row instead of exposing `Product Order Capture` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `order_management_hub.product_order_capture` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `ProductOrderCaptureStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Product Order Capture` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `order_management_hub.product_order_capture` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `ProductOrderCaptureService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/02-bss-commercial/order-management-hub/v1/product-order-capture` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `order_management_hub.product_order_capture` columns and indexes; event replay tests validate `contracts/events/ProductOrderCaptureStateChangedEvent.json` and `order_management_hub.event_outbox` ordering.

### DT-02-order-management-hub-P02-T002: Build Product Order Capture workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P02 - Product Order Capture And Decomposition |
| Priority | P1 |
| Source evidence | [Product Order Capture](../features/product-order-capture.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../order-management-hub.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Product Order Capture |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/product-order-capture/`, `tests/e2e/product-order-capture.spec.ts`, Grafana panel `product-order-capture`, and `docs/operations-runbook.md#product-order-capture` |
| Dependencies | DT-02-order-management-hub-P02-T001 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/product-order-capture/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas authorized operator.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/order-management-hub/product-order-capture`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Product Order Capture` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `product-order-capture` refreshes, then it shows the metric and links to `docs/operations-runbook.md#product-order-capture`.

#### Definition Of Done

- `frontend/src/app/pages/product-order-capture/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/product-order-capture.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Product Order Capture` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Product Order Capture` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/product-order-capture.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-02-order-management-hub-P02-T003: Build Order Decomposition API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P02 - Product Order Capture And Decomposition |
| Priority | P0 |
| Source evidence | [Order Decomposition](../features/order-decomposition.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../order-management-hub.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Order Decomposition |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/bsscommercial/ordermanagementhub/OrderDecompositionController.java`, `order_management_hub.order_decomposition`, `contracts/events/OrderDecompositionStateChangedEvent.json`, and `/api/02-bss-commercial/order-management-hub/v1/order-decomposition` |
| Dependencies | DT-02-order-management-hub-P02-T001 |
| Outputs | `OrderDecompositionController`, `OrderDecompositionService`, `order_management_hub.order_decomposition` migration, `OrderDecompositionStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/02-bss-commercial/order-management-hub/v1/order-decomposition` using TMF621, TMF622, TMF641, TMF652, TMF701, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Order Decomposition` state in `order_management_hub.order_decomposition` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `OrderDecompositionStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas authorized operator and objects order decomposition; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/02-bss-commercial/order-management-hub/v1/order-decomposition`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `order_management_hub.order_decomposition.id`, and appends `OrderDecompositionStateChangedEvent` to `order_management_hub.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/02-bss-commercial/order-management-hub/v1/order-decomposition/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Order Decomposition` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `order_management_hub.order_decomposition` is required.

#### Definition Of Done

- `OrderDecompositionController`, service, repository, DTOs, validation, error model, and migration for `order_management_hub.order_decomposition` are committed under `ts-bss-order-management-hub`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/02-bss-commercial/order-management-hub/v1/order-decomposition`, `order_management_hub.order_decomposition`, and `OrderDecompositionStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/02-bss-commercial/order-management-hub/v1/order-decomposition` return `403` and write a denial audit row instead of exposing `Order Decomposition` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `order_management_hub.order_decomposition` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `OrderDecompositionStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Order Decomposition` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `order_management_hub.order_decomposition` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `OrderDecompositionService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/02-bss-commercial/order-management-hub/v1/order-decomposition` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `order_management_hub.order_decomposition` columns and indexes; event replay tests validate `contracts/events/OrderDecompositionStateChangedEvent.json` and `order_management_hub.event_outbox` ordering.

### DT-02-order-management-hub-P02-T004: Build Order Decomposition workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P02 - Product Order Capture And Decomposition |
| Priority | P1 |
| Source evidence | [Order Decomposition](../features/order-decomposition.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../order-management-hub.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Order Decomposition |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/order-decomposition/`, `tests/e2e/order-decomposition.spec.ts`, Grafana panel `order-decomposition`, and `docs/operations-runbook.md#order-decomposition` |
| Dependencies | DT-02-order-management-hub-P02-T003 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/order-decomposition/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas authorized operator.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/order-management-hub/order-decomposition`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Order Decomposition` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `order-decomposition` refreshes, then it shows the metric and links to `docs/operations-runbook.md#order-decomposition`.

#### Definition Of Done

- `frontend/src/app/pages/order-decomposition/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/order-decomposition.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Order Decomposition` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Order Decomposition` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/order-decomposition.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-02-order-management-hub-P02-T005: Prove Product Order Capture And Decomposition release gate, replay, and handoff evidence

| Field | Value |
| --- | --- |
| Phase | P02 - Product Order Capture And Decomposition |
| Priority | P1 |
| Source evidence | [Product Order Capture](../features/product-order-capture.md), [Order Decomposition](../features/order-decomposition.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../order-management-hub.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Product Order Capture And Decomposition |
| Build area | Test/Ops/Release/Event |
| Target artifact | `tests/release/product-order-capture-and-decomposition.spec.ts`, `docs/release-notes/product-order-capture-and-decomposition.md`, Grafana dashboard `product-order-capture-and-decomposition`, and replay fixtures |
| Dependencies | DT-02-order-management-hub-P02-T002, DT-02-order-management-hub-P02-T004 |
| Outputs | Release-gate test, replay/reconciliation evidence, accessibility/security/performance reports, dashboard/runbook links, support handoff notes |
| Missing evidence | No |

#### Implementation Notes

- Create a release-gate checklist for `product-order-capture-and-decomposition` covering Product Order Capture, Order Decomposition, with happy path, assisted path, negative path, edge cases, event replay, data reconciliation, security, accessibility, performance, and support evidence.
- Record producer and consumer acknowledgements for phase events, reconcile `order_management_hub.event_outbox`, and link replay fixtures and correlation IDs.
- Update `docs/operations-runbook.md`, `docs/release-notes/product-order-capture-and-decomposition.md`, and `development-task-tracker.md` with release evidence and unresolved blockers.

#### Acceptance Criteria

1. Given all tasks in `P02-product-order-capture-and-decomposition.md` are complete, when `tests/release/product-order-capture-and-decomposition.spec.ts` runs, then it returns exit code `0` and links evidence for UI, API, data, event, security, ops, and test gates.
2. Given a consumer rejects an event from `product-order-capture-and-decomposition`, when replay is triggered, then the replay fixture preserves `$.correlationId`, `$.eventId`, and consumer acknowledgement state.
3. Given release notes are generated, when support reviews `docs/release-notes/product-order-capture-and-decomposition.md`, then open blockers, rollback steps, runbook links, and ownership contacts are present.

#### Definition Of Done

- `tests/release/product-order-capture-and-decomposition.spec.ts`, replay fixtures, dashboard/runbook links, and release notes are committed.
- Accessibility, security, contract, migration, event replay, performance, and operational-readiness evidence is linked from the tracker.
- Open blockers have owner, due date, target increment, and rollback or removal criteria.

#### Negative Scenarios

- Do not mark the phase Done if event replay, reconciliation, accessibility, security, or downstream acknowledgement evidence is missing.
- Do not release `product-order-capture-and-decomposition` with unresolved cross-app writes, direct schema coupling, or stale source authority assumptions.
- Do not suppress failed release gates; record failures with owner, due date, and target increment.

#### Edge Cases

- Coordinated release gates may require downstream app windows; record scheduling, owner, and fallback route in release notes.
- Historical backfill, replay, bulk update, or migration repair runs must include preview, partial failure report, and rollback evidence.
- High-volume launch periods require dashboard thresholds, alert owners, queue back-pressure, and support escalation paths.

#### Test Expectations

- `tests/release/product-order-capture-and-decomposition.spec.ts`, `mvn test`, OpenAPI/event replay tests, Flyway checks, Playwright/Cypress E2E, accessibility, security, and k6/performance gates pass.
- `docker compose config`, clean-checkout smoke, `helm lint`, Kubernetes dry-run, dashboard JSON validation, and runbook link checks pass.
- Tracker evidence links command output, PRs, screenshots, replay payloads, dashboards, release notes, and support handoff notes.
