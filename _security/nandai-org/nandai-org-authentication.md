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
- filename: nandai-org-studio-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) Studio API
  slug: nandai-org-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-studio-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nandai AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nandai AI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Nandai AI
provider_slug: nandai-org
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Destiny account JWT bearer token for authenticated or higher-quota studio requests; zero-auth public GET endpoints and Streamable-HTTP MCP tools require no credentials.
  name: DestinyBearerAuth
  scheme: bearer
  sources:
  - openapi/nandai-org-billing-api-openapi.yml
  - openapi/nandai-org-discovery-api-openapi.yml
  - openapi/nandai-org-health-api-openapi.yml
  - openapi/nandai-org-markets-api-openapi.yml
  - openapi/nandai-org-mcp-api-openapi.yml
  - openapi/nandai-org-seo-api-openapi.yml
  - openapi/nandai-org-studio-api-openapi.yml
  type: http
slug: nandai-org-authentication
source_filename: nandai-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://nandai.org/openapi.json\n- https://nandai.org/for-agents\nsummary:\n  types:\n  - http\nschemes:\n- name: DestinyBearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Destiny account JWT bearer token for authenticated or higher-quota studio requests; zero-auth public\n    GET endpoints and Streamable-HTTP MCP tools require no credentials.\n  sources:\n  - openapi/nandai-org-billing-api-openapi.yml\n  - openapi/nandai-org-discovery-api-openapi.yml\n  - openapi/nandai-org-health-api-openapi.yml\n  - openapi/nandai-org-markets-api-openapi.yml\n  - openapi/nandai-org-mcp-api-openapi.yml\n  - openapi/nandai-org-seo-api-openapi.yml\n  - openapi/nandai-org-studio-api-openapi.yml\ndocs: https://nandai.org/for-agents\nanonymous_access: Anonymous calls are allowed on every operation; the operations listed under optional_auth also\n  accept a bearer JWT.\noptional_auth:\n- invokeStreamableHttpMcpJsonRpc\n\
  - runTechnicalSeoAudit\n- verifyCitationsAndOriginality\n- createBillingCheckoutSession\nproof_of_work:\n  header: X-Destiny-PoW\n  note: Accepted in place of a token on runTechnicalSeoAudit and verifyCitationsAndOriginality. It is described\n    in prose and is not a declared security scheme.\n"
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
- MCP
---
