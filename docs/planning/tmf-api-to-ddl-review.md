# Order Management Hub TMF API To DDL Review

Reviewed: 2026-06-14

Status: Complete for baseline app implementation. Endpoint-specific contract tests and final story-level field promotion still happen during build.

## Scope

This review covers `order_management_hub` in suite database `ts_bss_commercial`. It uses the local TMF Open API reference set, the suite data model, the API-to-DDL traceability matrix, and the V001 starter DDL.

The review confirms that the app can move into implementation with a V002 typed DDL baseline while preserving full TMF payload compatibility through validated `tmf_payload`, typed common TMF columns, and normalized support tables.

## TMF API Baseline Selection

| TMF API | Local baseline spec | Resources/path roots reviewed | V001 table groups |
| --- | --- | --- | --- |
| TMF622 | `references/tmforum-open-apis/openapi-specs/TMF622_ProductOrder/TMF622-ProductOrdering-v5.0.0.oas.yaml` | `cancelProductOrder`, `productOrder` | product_order; product_order_item; order_decomposition_plan; customer_draft_action references |
| TMF641 | `references/tmforum-open-apis/openapi-specs/TMF641_ServiceOrder/TMF641_Service_Ordering_Management_API_v4.1.0_swagger.json` | `cancelServiceOrder`, `serviceOrder` | service_order_execution; product_order_decomposition_plan references |
| TMF652 | `references/tmforum-open-apis/openapi-specs/TMF652_ResourceOrderManagement/TMF652_Resource_Order_Management_API_v4.0.0_swagger.json` | `cancelResourceOrder`, `resourceOrder` | resource_order_execution; order_decomposition_plan references |
| TMF701 | `references/tmforum-open-apis/openapi-specs/TMF701_ProcessFlow/TMF701-ProcessFlow-v4.0.0.swagger.json` | `processFlow` | process_definition; process_version; work_queue; task; provisioning_workflow_state |
| TMF621 | `references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket/TMF621-Trouble_Ticket-v5.0.1.oas.yaml` | `troubleTicket`, `troubleTicketSpecification` | trouble_ticket; service_problem; operational_incident; care_case references in BSS |

## Current DDL Coverage

Current starter DDL is in `database/postgres/suites/ts_bss_commercial/V001__create_app_schemas_and_starter_tables.sql` under schema `order_management_hub`.

| Current table | TMF purpose | V002 decision |
| --- | --- | --- |
| `order_management_hub.product_order` | Starter table for Order Management Hub; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V004__refine_order_management_hub_tmf_core.sql` |
| `order_management_hub.product_order_item` | Starter table for Order Management Hub; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V004__refine_order_management_hub_tmf_core.sql` |
| `order_management_hub.order_decomposition_plan` | Starter table for Order Management Hub; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V004__refine_order_management_hub_tmf_core.sql` |
| `order_management_hub.order_jeopardy` | Starter table for Order Management Hub; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V004__refine_order_management_hub_tmf_core.sql` |
| `order_management_hub.order_fallout` | Starter table for Order Management Hub; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V004__refine_order_management_hub_tmf_core.sql` |
| `order_management_hub.order_reference_snapshot` | Starter table for Order Management Hub; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V004__refine_order_management_hub_tmf_core.sql` |
| `order_management_hub.event_outbox` | App outbox for domain and TMF notification events. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V004__refine_order_management_hub_tmf_core.sql` |

## Resource To Table Decisions

| TMF API/resource | Master or anchor table | Path coverage | Promoted field candidates | Field handling strategy |
| --- | --- | --- | --- | --- |
| TMF622 `cancelProductOrder` | `order_management_hub.product_order` | `/cancelProductOrder`, `/cancelProductOrder/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF622 `productOrder` | `order_management_hub.product_order` | `/productOrder`, `/productOrder/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF641 `cancelServiceOrder` | `order_management_hub.product_order` | `/cancelServiceOrder`, `/cancelServiceOrder/{id}` | `id`, `href`, `cancellationDate`, `cancellationReason`, `category`, `completionDate`, `description`, `expectedCompletionDate` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF641 `serviceOrder` | `order_management_hub.product_order` | `/serviceOrder`, `/serviceOrder/{id}` | `id`, `href`, `cancellationDate`, `cancellationReason`, `category`, `completionDate`, `description`, `expectedCompletionDate` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF652 `cancelResourceOrder` | `order_management_hub.order_decomposition_plan` | `/cancelResourceOrder`, `/cancelResourceOrder/{id}` | `id`, `href`, `category`, `completionDate`, `description`, `expectedCompletionDate`, `externalId`, `name` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF652 `resourceOrder` | `order_management_hub.order_decomposition_plan` | `/resourceOrder`, `/resourceOrder/{id}` | `id`, `href`, `category`, `completionDate`, `description`, `expectedCompletionDate`, `externalId`, `name` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF701 `processFlow` | `order_management_hub.product_order` | `/processFlow`, `/processFlow/{id}`, `/processFlow/{processFlowId}/taskFlow` | `id`, `href`, `processFlowDate`, `processFlowSpecification`, `channel`, `characteristic`, `relatedEntity`, `relatedParty` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF621 `troubleTicket` | `order_management_hub.product_order` | `/troubleTicket`, `/troubleTicket/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF621 `troubleTicketSpecification` | `order_management_hub.product_order` | `/troubleTicketSpecification`, `/troubleTicketSpecification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |

## V002 DDL Refinement

Migration: `database/postgres/suites/ts_bss_commercial/V004__refine_order_management_hub_tmf_core.sql`

The migration adds this implementation baseline for the app:

| Area | Decision |
| --- | --- |
| Common TMF fields | Add reusable typed columns such as `tmf_id`, `tmf_href`, `tmf_type`, `tmf_base_type`, `tmf_schema_location`, `tmf_referred_type`, `tmf_name`, `tmf_description`, `tmf_lifecycle_status`, `tmf_state`, dates, priority, and external ID to every V001 app table. |
| Full TMF compatibility | Keep the V001 `tmf_payload` column as the complete validated TMF resource snapshot for fields that are not yet promoted to typed columns. |
| Characteristics and references | Add normalized `tmf_characteristic`, `tmf_resource_reference`, `tmf_external_identifier`, `tmf_related_party`, `tmf_note`, `tmf_attachment`, and `tmf_relationship` support tables. |
| API/resource map | Add `tmf_api_resource_map` rows for the selected local TMF APIs and resource roots. |
| Event contracts | Add baseline event contract rows for create, update, state-change, and delete events per reviewed API resource. |
| Privacy and audit | Add table-level privacy, retention, legal-hold, residency, masking, and audit policy rows. |
| High-volume candidates | `order_management_hub.event_outbox` |

## Event Contract Baseline

Events are registered in `order_management_hub.event_contract` using `order_management_hub.event_outbox` as the publication basis. Consumers must be added when integrations are designed; no app should directly write another app schema.

## Privacy, Retention, And Audit Baseline

| Table | Data classification | Retention class | Audit level |
| --- | --- | --- | --- |
| `order_management_hub.product_order` | confidential | business_lifecycle | standard-high |
| `order_management_hub.product_order_item` | confidential | business_lifecycle | standard-high |
| `order_management_hub.order_decomposition_plan` | confidential | business_lifecycle | standard-high |
| `order_management_hub.order_jeopardy` | confidential | business_lifecycle | standard-high |
| `order_management_hub.order_fallout` | confidential | business_lifecycle | standard-high |
| `order_management_hub.order_reference_snapshot` | confidential | business_lifecycle | standard-high |
| `order_management_hub.event_outbox` | confidential | business_lifecycle | standard-high |

## Build Gate Result

| Gate item | Result |
| --- | --- |
| API/resource review | Complete for baseline implementation |
| V002 typed DDL | Complete: `database/postgres/suites/ts_bss_commercial/V004__refine_order_management_hub_tmf_core.sql` |
| Event contract register | Baseline complete |
| Privacy/retention/audit classification | Baseline complete |
| Remaining implementation control | Validate exact endpoint operations and contract tests as Angular/Spring Boot features are built |
