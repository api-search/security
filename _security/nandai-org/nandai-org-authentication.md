---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nandai-org-billing-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) Billing API
  slug: nandai-org-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-billing-api-openapi.yml
- filename: nandai-org-discovery-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) Discovery API
  slug: nandai-org-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-discovery-api-openapi.yml
- filename: nandai-org-health-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) Health API
  slug: nandai-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-health-api-openapi.yml
- filename: nandai-org-markets-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) Markets API
  slug: nandai-org-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-markets-api-openapi.yml
- filename: nandai-org-mcp-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) MCP API
  slug: nandai-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-mcp-api-openapi.yml
- filename: nandai-org-seo-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) SEO API
  slug: nandai-org-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-seo-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Nandai Jewels (Destiny) Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nandai Jewels (Destiny) secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Nandai Jewels (Destiny)
provider_slug: nandai-org
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Destiny account bearer token for optional authenticated endpoints; public verification and Streamable-HTTP MCP endpoints require no authentication.
  name: DestinyBearerAuth
  scheme: bearer
  sources:
  - openapi/api_nandai_org_openapi.json
  - openapi/docs_nandai_org_openapi.json
  - openapi/nandai_org_openapi.json
  type: http
slug: nandai-org-authentication
source_filename: nandai-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: derived\nsource: openapi/api_nandai_org_openapi.json, openapi/docs_nandai_org_openapi.json, openapi/nandai_org_openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: DestinyBearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Destiny account bearer token for optional authenticated endpoints; public verification\n    and Streamable-HTTP MCP endpoints require no authentication.\n  sources:\n  - openapi/api_nandai_org_openapi.json\n  - openapi/docs_nandai_org_openapi.json\n  - openapi/nandai_org_openapi.json\n"
source_yaml_url: https://artifacts.apis.io/nandai-org/authentication/nandai-org-authentication.yml
summary_line: http · 1 scheme
tags:
- AI Studios
- PDF Tools
- CAD
- SEO
- Financial-Tools
- Post-Quantum Security
- Market Data
- Citation Verification
---
