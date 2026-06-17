# Order Management Hub Phase Discovery

## App Identity

| Field | Value |
| --- | --- |
| Suite | BSS Commercial |
| App | Order Management Hub |
| App slug | `order-management-hub` |
| Implementation repo | `ts-bss-order-management-hub` |
| Database | `ts_bss_commercial` |
| Schema | `order_management_hub` |
| APIs | TMF622, TMF641, TMF652, TMF701, TMF621 |
| Generated date | 2026-06-17 |
| Phase/task signature | 6 phases / P01=14, P02=5, P03=3, P04=5, P05=3, P06=3 |

Phase count decision: 6 phases are evidence-derived from the current app-repo state, P01 runtime bootstrap requirements, and 7 build-ready feature files grouped by lifecycle, UI/API/data/event ownership, integration risk, and release gates.

Repeated skeleton audit: Evidence-derived and accepted for this app. Even when another app shares a phase/task-count signature, this discovery file cites this app's feature files, phase files, current repo state, and split/merge decisions; regenerate and split or merge phases if those inputs change.

## Input Evidence Inventory

| Evidence | Link | Status |
| --- | --- | --- |
| App implementation usage | [../implementation-file-usage.md](../implementation-file-usage.md) | Present |
| App README | [../README.md](../README.md) | Present |
| Modules and features | [../modules-and-features.md](../modules-and-features.md) | Present |
| Personas and journeys | [../personas-and-user-journeys.md](../personas-and-user-journeys.md) | Present |
| Suite data model | [../../data-model.md](../../data-model.md) | Present |
| Suite tech/UI guidance | [../../tech-and-ui-guidance.md](../../tech-and-ui-guidance.md) | Present |
| Suite implementation guide | [../../implementation-file-usage-guide.md](../../implementation-file-usage-guide.md) | Present |
| Repository strategy | [../../../../repository-strategy.md](../../../../repository-strategy.md) | Present |
| Feature: MACD Decomposition And Dependency Graph | [../features/macd-decomposition-and-dependency-graph.md](../features/macd-decomposition-and-dependency-graph.md) | Present |
| Feature: Order Amendment Cancellation And Rollback | [../features/order-amendment-cancellation-and-rollback.md](../features/order-amendment-cancellation-and-rollback.md) | Present |
| Feature: Order Decomposition | [../features/order-decomposition.md](../features/order-decomposition.md) | Present |
| Feature: Order Fallout And Exception | [../features/order-fallout-and-exception.md](../features/order-fallout-and-exception.md) | Present |
| Feature: Order Orchestration And Jeopardy | [../features/order-orchestration-and-jeopardy.md](../features/order-orchestration-and-jeopardy.md) | Present |
| Feature: Order Reconciliation Promise Date And Bulk Projects | [../features/order-reconciliation-promise-date-and-bulk-projects.md](../features/order-reconciliation-promise-date-and-bulk-projects.md) | Present |
| Feature: Product Order Capture | [../features/product-order-capture.md](../features/product-order-capture.md) | Present |

## App Repository Current State Inventory

| Marker | Value |
| --- | --- |
| Repo exists | Yes |
| Runnable frontend: | No |
| Runnable backend: | No |
| App-specific migrations: | Yes |
| OpenAPI contract | Yes |
| Event contracts | Yes |
| Deployment skeleton | Yes |
| CI workflow | No |
| Current implementation conclusion: | Keep the zero-to-one foundation explicit until runnable frontend, backend, migrations, contracts, CI, deployment, and proof-slice evidence are all present in `ts-bss-order-management-hub`. |

## Feature/Module Cluster Analysis

| Feature | Feature ID | Source detail carried into tasks | Implementing task IDs | Phase |
| --- | --- | --- | --- | --- |
| [MACD Decomposition And Dependency Graph](../features/macd-decomposition-and-dependency-graph.md) | F-order-management-hub-001 |  | DT-02-order-management-hub-P03-T001, DT-02-order-management-hub-P03-T002, DT-02-order-management-hub-P03-T003 | P03 - Macd Decomposition And Dependency Graph |
| [Order Amendment Cancellation And Rollback](../features/order-amendment-cancellation-and-rollback.md) | F-order-management-hub-001 |  | DT-02-order-management-hub-P05-T001, DT-02-order-management-hub-P05-T002, DT-02-order-management-hub-P05-T003 | P05 - Order Amendment Cancellation And Rollback |
| [Order Decomposition](../features/order-decomposition.md) | F-order-management-hub-001 |  | DT-02-order-management-hub-P02-T003, DT-02-order-management-hub-P02-T004, DT-02-order-management-hub-P02-T005 | P02 - Product Order Capture And Decomposition |
| [Order Fallout And Exception](../features/order-fallout-and-exception.md) | F-order-management-hub-001 |  | DT-02-order-management-hub-P04-T003, DT-02-order-management-hub-P04-T004, DT-02-order-management-hub-P04-T005 | P04 - Order Orchestration Jeopardy And Fallout Management |
| [Order Orchestration And Jeopardy](../features/order-orchestration-and-jeopardy.md) | F-order-management-hub-001 |  | DT-02-order-management-hub-P04-T001, DT-02-order-management-hub-P04-T002, DT-02-order-management-hub-P04-T005 | P04 - Order Orchestration Jeopardy And Fallout Management |
| [Order Reconciliation Promise Date And Bulk Projects](../features/order-reconciliation-promise-date-and-bulk-projects.md) | F-order-management-hub-001 |  | DT-02-order-management-hub-P06-T001, DT-02-order-management-hub-P06-T002, DT-02-order-management-hub-P06-T003 | P06 - Reconciliation Promise Date And Bulk Project Coordination |
| [Product Order Capture](../features/product-order-capture.md) | F-order-management-hub-001 |  | DT-02-order-management-hub-P02-T001, DT-02-order-management-hub-P02-T002, DT-02-order-management-hub-P02-T005 | P02 - Product Order Capture And Decomposition |

## Phase Decision Matrix

| Phase file | Task count | Evidence basis | Exit gate |
| --- | --- | --- | --- |
| [P01-from-scratch-app-foundation-and-delivery-runtime.md](P01-from-scratch-app-foundation-and-delivery-runtime.md) | 14 | The planning pack and local repo inspection do not prove a complete runnable implementation for `ts-bss-order-management-hub`; this from-scratch foundation phase creates the app-root runtime, governance, contracts, data, CI, deployment, observability, and proof slice before feature delivery. | A clean checkout of `ts-bss-order-management-hub` can run Angular and Spring Boot, apply `order_management_hub` migrations, validate contracts/events, run Docker Compose and Helm checks, and prove one UI/API/data/event slice. |
| [P02-product-order-capture-and-decomposition.md](P02-product-order-capture-and-decomposition.md) | 5 | Build the Product Order Capture, Order Decomposition capability cluster for Order Management Hub, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Order Management Hub can execute the Product Order Capture, Order Decomposition workflows through UI, API, `order_management_hub` persistence, outbox events, audit evidence, and release tests. |
| [P03-macd-decomposition-and-dependency-graph.md](P03-macd-decomposition-and-dependency-graph.md) | 3 | Build the MACD Decomposition And Dependency Graph capability cluster for Order Management Hub, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Order Management Hub can execute the MACD Decomposition And Dependency Graph workflows through UI, API, `order_management_hub` persistence, outbox events, audit evidence, and release tests. |
| [P04-order-orchestration-jeopardy-and-fallout-management.md](P04-order-orchestration-jeopardy-and-fallout-management.md) | 5 | Build the Order Orchestration And Jeopardy, Order Fallout And Exception capability cluster for Order Management Hub, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Order Management Hub can execute the Order Orchestration And Jeopardy, Order Fallout And Exception workflows through UI, API, `order_management_hub` persistence, outbox events, audit evidence, and release tests. |
| [P05-order-amendment-cancellation-and-rollback.md](P05-order-amendment-cancellation-and-rollback.md) | 3 | Build the Order Amendment Cancellation And Rollback capability cluster for Order Management Hub, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Order Management Hub can execute the Order Amendment Cancellation And Rollback workflows through UI, API, `order_management_hub` persistence, outbox events, audit evidence, and release tests. |
| [P06-reconciliation-promise-date-and-bulk-project-coordination.md](P06-reconciliation-promise-date-and-bulk-project-coordination.md) | 3 | Build the Order Reconciliation Promise Date And Bulk Projects capability cluster for Order Management Hub, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Order Management Hub can execute the Order Reconciliation Promise Date And Bulk Projects workflows through UI, API, `order_management_hub` persistence, outbox events, audit evidence, and release tests. |

## Split/Merge Decisions

- P01 remains the app-runtime foundation because the local repo inspection does not prove a complete runnable implementation for `ts-bss-order-management-hub`.
- Feature phases are grouped from source `features/*.md` files by lifecycle ownership, UI workbench/API/data/event coupling, security/privacy controls, observability, and release-test needs.
- Every feature file appears in task `Source evidence`, the tracker coverage matrix, and this discovery artifact; tracker-only feature references are not accepted as coverage.
- Generic phase names from older task packs are retired by this refresh and replaced with feature-derived phase names.

## Validator and Regeneration Notes

- Run `python3 telcosuite-skills/skills/tmf-dev-task-planner/scripts/validate_dev_tasks.py --root ts-planning/planning/suite-details/02-bss-commercial/order-management-hub --strict` after refresh.
- Re-run the mirror driver after validation so `ts-bss-order-management-hub/dev-tasks/` remains byte-identical to the planning source.
- If a source feature changes, refresh this app pack and verify phase count, feature coverage, task detail quality, and mirror parity again.
