---
anonymous_access: false
api_key_in: []
api_specs:
- filename: organizely-adjustment-reasons-api-openapi.yml
  format: yaml
  label: Organizely Adjustment Reasons API
  slug: organizely-adjustment-reasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-adjustment-reasons-api-openapi.yml
- filename: organizely-bills-of-materials-api-openapi.yml
  format: yaml
  label: Organizely Bills of Materials API
  slug: organizely-bills-of-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-bills-of-materials-api-openapi.yml
- filename: organizely-custom-field-definitions-api-openapi.yml
  format: yaml
  label: Organizely Custom Field Definitions API
  slug: organizely-custom-field-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-custom-field-definitions-api-openapi.yml
- filename: organizely-inventory-adjustments-api-openapi.yml
  format: yaml
  label: Organizely Inventory Adjustments API
  slug: organizely-inventory-adjustments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-inventory-adjustments-api-openapi.yml
- filename: organizely-inventory-bins-api-openapi.yml
  format: yaml
  label: Organizely Inventory Bins API
  slug: organizely-inventory-bins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-inventory-bins-api-openapi.yml
- filename: organizely-inventory-levels-api-openapi.yml
  format: yaml
  label: Organizely Inventory Levels API
  slug: organizely-inventory-levels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-inventory-levels-api-openapi.yml
- filename: organizely-inventory-lots-api-openapi.yml
  format: yaml
  label: Organizely Inventory Lots API
  slug: organizely-inventory-lots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-inventory-lots-api-openapi.yml
- filename: organizely-lots-api-openapi.yml
  format: yaml
  label: Organizely Lots API
  slug: organizely-lots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-lots-api-openapi.yml
- filename: organizely-production-batches-api-openapi.yml
  format: yaml
  label: Organizely Production Batches API
  slug: organizely-production-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-production-batches-api-openapi.yml
- filename: organizely-products-api-openapi.yml
  format: yaml
  label: Organizely Products API
  slug: organizely-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-products-api-openapi.yml
- filename: organizely-purchase-orders-api-openapi.yml
  format: yaml
  label: Organizely Purchase Orders API
  slug: organizely-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-purchase-orders-api-openapi.yml
- filename: organizely-sales-channels-api-openapi.yml
  format: yaml
  label: Organizely Sales Channels API
  slug: organizely-sales-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-sales-channels-api-openapi.yml
- filename: organizely-store-locations-api-openapi.yml
  format: yaml
  label: Organizely Store Locations API
  slug: organizely-store-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-store-locations-api-openapi.yml
- filename: organizely-suppliers-api-openapi.yml
  format: yaml
  label: Organizely Suppliers API
  slug: organizely-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-suppliers-api-openapi.yml
- filename: organizely-variant-suppliers-api-openapi.yml
  format: yaml
  label: Organizely Variant Suppliers API
  slug: organizely-variant-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-variant-suppliers-api-openapi.yml
- filename: organizely-variants-api-openapi.yml
  format: yaml
  label: Organizely Variants API
  slug: organizely-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-variants-api-openapi.yml
- filename: organizely-work-orders-api-openapi.yml
  format: yaml
  label: Organizely Work Orders API
  slug: organizely-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-work-orders-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Organizely Authentication
name_suffix: Authentication
oauth_flows: []
overview: Organizely secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Organizely
provider_slug: organizely
scheme_count: 2
schemes:
- description: '`Authorization: Bearer <key>`. Keys start with `orgz_`, are created under Settings > API Keys (admin only), are shown once, and must carry the scope each endpoint requires (`purchase_orders:read`, `products:read`, `inventory:read`, `inventory_adjustments:read`, `suppliers:read`, `suppliers:write`, `sales_channels:read`, `lots:read`, or `work_orders:read` — see each operation''s `403`). A key''s scop'
  key_prefix: orgz_
  management: Created under Settings > API Keys (requires the API keys permission, admins by default); shown once, stored as a hash; scopes fixed at creation; revocation takes effect immediately.
  name: bearerAuth
  scheme: bearer
  scopes:
  - purchase_orders:read
  - products:read
  - inventory:read
  - inventory_adjustments:read
  - suppliers:read
  - suppliers:write
  - sales_channels:read
  - lots:read
  - work_orders:read
  sources:
  - openapi/organizely-openapi.yml
  - https://docs.organizely.io/p/8sDppyTm21qxLI/API-keys-and-the-Business-Intelligence-API
  type: http
- applies_to: https://organizely.io/api/mcp
  description: Personal MCP credential created under Settings > MCP (needs the Create MCP keys permission), scoped to read-only areas chosen at creation, expiring after 1-365 days (default 90).
  key_prefix: orgz_mcp_
  name: mcpCredential
  scheme: bearer
  sources:
  - https://docs.organizely.io/p/5S_jcnDOTP5Vnt/Connect-AI-assistants-to-Organizely-MCP
  type: http
slug: organizely-authentication
source_filename: organizely-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.organizely.io/p/8sDppyTm21qxLI/API-keys-and-the-Business-Intelligence-API\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: '`Authorization: Bearer <key>`. Keys start with `orgz_`, are created under Settings > API Keys (admin only), are shown once, and must carry the scope each endpoint requires (`purchase_orders:read`, `products:read`, `inventory:read`, `inventory_adjustments:read`, `suppliers:read`, `suppliers:write`, `sales_channels:read`, `lots:read`, or `work_orders:read` — see each operation''s `403`). A key''s scop'\n  sources:\n  - openapi/organizely-openapi.yml\n  - https://docs.organizely.io/p/8sDppyTm21qxLI/API-keys-and-the-Business-Intelligence-API\n  key_prefix: orgz_\n  scopes:\n  - purchase_orders:read\n  - products:read\n  - inventory:read\n  - inventory_adjustments:read\n  - suppliers:read\n  - suppliers:write\n  - sales_channels:read\n\
  \  - lots:read\n  - work_orders:read\n  management: Created under Settings > API Keys (requires the API keys permission, admins by default); shown once, stored as a hash; scopes fixed at creation; revocation takes effect immediately.\n- name: mcpCredential\n  type: http\n  scheme: bearer\n  applies_to: https://organizely.io/api/mcp\n  key_prefix: orgz_mcp_\n  description: Personal MCP credential created under Settings > MCP (needs the Create MCP keys permission), scoped to read-only areas chosen at creation, expiring after 1-365 days (default 90).\n  sources:\n  - https://docs.organizely.io/p/5S_jcnDOTP5Vnt/Connect-AI-assistants-to-Organizely-MCP\ndocs: https://docs.organizely.io/p/8sDppyTm21qxLI/API-keys-and-the-Business-Intelligence-API\nrelated_docs:\n- https://docs.organizely.io/p/5S_jcnDOTP5Vnt/Connect-AI-assistants-to-Organizely-MCP\n- https://organizely.io/api-docs\n"
source_yaml_url: https://artifacts.apis.io/organizely/authentication/organizely-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Manufacturing
- Inventory
- Purchasing
- ERP
- Shopify
- MCP
- Business Intelligence
---
