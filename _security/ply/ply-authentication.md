---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: ply-categories-api-openapi.yml
  format: yaml
  label: Ply Categories API
  slug: ply-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-categories-api-openapi.yml
- filename: ply-custom-fields-api-openapi.yml
  format: yaml
  label: Ply Custom Fields API
  slug: ply-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-custom-fields-api-openapi.yml
- filename: ply-equipment-api-openapi.yml
  format: yaml
  label: Ply Equipment API
  slug: ply-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-equipment-api-openapi.yml
- filename: ply-field-requests-api-openapi.yml
  format: yaml
  label: Ply Field Requests API
  slug: ply-field-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-field-requests-api-openapi.yml
- filename: ply-inventory-counts-api-openapi.yml
  format: yaml
  label: Ply Inventory Counts API
  slug: ply-inventory-counts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-inventory-counts-api-openapi.yml
- filename: ply-inventory-history-api-openapi.yml
  format: yaml
  label: Ply Inventory History API
  slug: ply-inventory-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-inventory-history-api-openapi.yml
- filename: ply-jobs-api-openapi.yml
  format: yaml
  label: Ply Jobs API
  slug: ply-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-jobs-api-openapi.yml
- filename: ply-kits-api-openapi.yml
  format: yaml
  label: Ply Kits API
  slug: ply-kits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-kits-api-openapi.yml
- filename: ply-locations-api-openapi.yml
  format: yaml
  label: Ply Locations API
  slug: ply-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-locations-api-openapi.yml
- filename: ply-materials-api-openapi.yml
  format: yaml
  label: Ply Materials API
  slug: ply-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-materials-api-openapi.yml
- filename: ply-pick-lists-api-openapi.yml
  format: yaml
  label: Ply Pick Lists API
  slug: ply-pick-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-pick-lists-api-openapi.yml
- filename: ply-purchase-orders-api-openapi.yml
  format: yaml
  label: Ply Purchase Orders API
  slug: ply-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-purchase-orders-api-openapi.yml
- filename: ply-reports-api-openapi.yml
  format: yaml
  label: Ply Reports API
  slug: ply-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-reports-api-openapi.yml
- filename: ply-returns-api-openapi.yml
  format: yaml
  label: Ply Returns API
  slug: ply-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-returns-api-openapi.yml
- filename: ply-rfqs-api-openapi.yml
  format: yaml
  label: Ply Rfqs API
  slug: ply-rfqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-rfqs-api-openapi.yml
- filename: ply-suppliers-api-openapi.yml
  format: yaml
  label: Ply Suppliers API
  slug: ply-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-suppliers-api-openapi.yml
- filename: ply-tags-api-openapi.yml
  format: yaml
  label: Ply Tags API
  slug: ply-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-tags-api-openapi.yml
- filename: ply-users-api-openapi.yml
  format: yaml
  label: Ply Users API
  slug: ply-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-users-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Ply Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ply secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Ply
provider_slug: ply
scheme_count: 1
schemes:
- description: Every request must include your API key in the API_KEY header.
  environments:
  - base_url: https://api.getply.com/api/v1
    name: Production
  - base_url: https://demo-api.getply.com/api/v1
    name: Demo
    note: Demo keys do not work in production and vice versa.
  in: header
  key_management: Owner or Admin creates keys in the Ply dashboard under Settings > Workspace > API Keys; the full key is shown only once.
  key_scopes:
  - access: List and get materials, variations
    scope: materials:read
  - access: Create, update, delete materials
    scope: materials:write
  - access: View material availability across locations
    scope: materials_availability:read
  - access: List and get kits, kit materials
    scope: kits:read
  - access: Create, update, delete kits, and set kit custom field values
    scope: kits:write
  - access: List and get purchase orders, line items
    scope: purchase_orders:read
  - access: Create, update, delete purchase orders and items
    scope: purchase_orders:write
  - access: List and get suppliers and supplier categories
    scope: suppliers:read
  - access: Create, update, delete suppliers and supplier categories
    scope: suppliers:write
  - access: List and get material categories and tags
    scope: categories:read
  - access: Create, update, delete material categories and tags
    scope: categories:write
  - access: List and get field requests
    scope: field_requests:read
  - access: Create, update, delete field requests; change status/priority
    scope: field_requests:write
  - access: List and get pick lists, pick list materials
    scope: pick_lists:read
  - access: Create, update, delete pick lists and materials
    scope: pick_lists:write
  - access: List and get returns, return items
    scope: returns:read
  - access: Create, update, delete returns and items
    scope: returns:write
  - access: List and get RFQs, RFQ suppliers
    scope: rfqs:read
  - access: Create, update RFQs; manage suppliers
    scope: rfqs:write
  - access: View inventory history and snapshots
    scope: inventory:read
  - access: Write access for inventory history
    scope: inventory:write
  - access: List and get inventory counts and count items
    scope: inventory_counts:read
  - access: Create and update inventory counts
    scope: inventory_counts:write
  - access: List and get locations, location materials
    scope: locations:read
  - access: List and get jobs, job materials, job equipment
    scope: jobs:read
  - access: Create, update, delete jobs; open and close them; add job materials
    scope: jobs:write
  - access: List and get equipment and serialized units
    scope: equipment:read
  - access: Set equipment custom field values
    scope: equipment:write
  - access: List equipment and kit custom field definitions
    scope: custom_fields:read
  - access: List and get users
    scope: users:read
  - access: Access low-stock, dead-shelf, usage, variance, and movement reports
    scope: reports:read
  name: ApiKeyAuth
  parameter: API_KEY
  scope_model: Write scopes do not include read access. GET requests need the resource read scope; POST, PUT, PATCH and DELETE need its write scope. A missing scope returns 403 Insufficient Scope.
  scoped: true
  sources:
  - openapi/ply-openapi.yml
  type: apiKey
slug: ply-authentication
source_filename: ply-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.getply.com/authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: API_KEY\n  sources:\n  - openapi/ply-openapi.yml\n  description: Every request must include your API key in the API_KEY header.\n  key_management: Owner or Admin creates keys in the Ply dashboard under Settings > Workspace > API Keys; the full key is shown only once.\n  scoped: true\n  scope_model: Write scopes do not include read access. GET requests need the resource read scope; POST, PUT, PATCH and DELETE need its write scope. A missing scope returns 403 Insufficient Scope.\n  key_scopes:\n  - scope: materials:read\n    access: List and get materials, variations\n  - scope: materials:write\n    access: Create, update, delete materials\n  - scope: materials_availability:read\n    access: View material availability across locations\n  - scope: kits:read\n\
  \    access: List and get kits, kit materials\n  - scope: kits:write\n    access: Create, update, delete kits, and set kit custom field values\n  - scope: purchase_orders:read\n    access: List and get purchase orders, line items\n  - scope: purchase_orders:write\n    access: Create, update, delete purchase orders and items\n  - scope: suppliers:read\n    access: List and get suppliers and supplier categories\n  - scope: suppliers:write\n    access: Create, update, delete suppliers and supplier categories\n  - scope: categories:read\n    access: List and get material categories and tags\n  - scope: categories:write\n    access: Create, update, delete material categories and tags\n  - scope: field_requests:read\n    access: List and get field requests\n  - scope: field_requests:write\n    access: Create, update, delete field requests; change status/priority\n  - scope: pick_lists:read\n    access: List and get pick lists, pick list materials\n  - scope: pick_lists:write\n    access: Create,\
  \ update, delete pick lists and materials\n  - scope: returns:read\n    access: List and get returns, return items\n  - scope: returns:write\n    access: Create, update, delete returns and items\n  - scope: rfqs:read\n    access: List and get RFQs, RFQ suppliers\n  - scope: rfqs:write\n    access: Create, update RFQs; manage suppliers\n  - scope: inventory:read\n    access: View inventory history and snapshots\n  - scope: inventory:write\n    access: Write access for inventory history\n  - scope: inventory_counts:read\n    access: List and get inventory counts and count items\n  - scope: inventory_counts:write\n    access: Create and update inventory counts\n  - scope: locations:read\n    access: List and get locations, location materials\n  - scope: jobs:read\n    access: List and get jobs, job materials, job equipment\n  - scope: jobs:write\n    access: Create, update, delete jobs; open and close them; add job materials\n  - scope: equipment:read\n    access: List and get equipment and\
  \ serialized units\n  - scope: equipment:write\n    access: Set equipment custom field values\n  - scope: custom_fields:read\n    access: List equipment and kit custom field definitions\n  - scope: users:read\n    access: List and get users\n  - scope: reports:read\n    access: Access low-stock, dead-shelf, usage, variance, and movement reports\n  environments:\n  - name: Production\n    base_url: https://api.getply.com/api/v1\n  - name: Demo\n    base_url: https://demo-api.getply.com/api/v1\n    note: Demo keys do not work in production and vice versa.\ndocs: https://docs.getply.com/authentication\nsources_searched:\n- https://docs.getply.com/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/ply/authentication/ply-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Inventory
- Procurement
- Purchase Orders
- Field Service Management
- Construction
- Trade
- Supply Chain
---
