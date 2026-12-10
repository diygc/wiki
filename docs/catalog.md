# Public catalog data

The [public catalog](https://diyer.tech/api/catalog.json) is a snapshot of published DIYER knowledge. Check its `schema_version` and validate its core fields against the [catalog 1.0 JSON Schema](catalog-v1.schema.json). Consumers can ignore additional fields. The schema documents fields needed to discover records and join them by their published IDs.

| Record | Links in the export |
| --- | --- |
| Project | `id` joins to `bomItems[].project_id`. The `slug` appears in the project URL. |
| BOM item | `component_id` joins to `components[].id`; `source_id`, when present, joins to `sources[].id`. |
| Product offer | `component_id` joins to a component and `supplier_id` joins to a supplier. A populated `affiliate_program_id` identifies an affiliate offer. See the [disclosure](https://diyer.tech/affiliate-disclosure/). |
| Procurement plan | `project_id` identifies the project and `rows` contain purchase and verification notes for individual BOM entries. |
| Manufacturing service | `supplier_id` joins to a supplier. A `quote_profile`, when present, describes capability evidence and quotation inputs. |
| Guide | `related` lists links to other published records. |

Check each project page for its Markdown, JSON and BOM CSV links. Use upstream sources named in each record to determine applicable licenses. Confirm current prices, stock, shipping and technical requirements with the seller. [Export index](https://diyer.tech/llms.txt) · [Corrections](https://diyer.tech/corrections/)
