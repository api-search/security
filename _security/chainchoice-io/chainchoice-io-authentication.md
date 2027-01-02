---
anonymous_access: false
api_key_in: []
api_specs:
- filename: chainchoice-io-compliance-api-openapi.yml
  format: yaml
  label: ChainChoice Compliance API
  slug: chainchoice-io-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-compliance-api-openapi.yml
- filename: chainchoice-io-partners-api-openapi.yml
  format: yaml
  label: ChainChoice Partners API
  slug: chainchoice-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-partners-api-openapi.yml
- filename: chainchoice-io-published-data-api-openapi.yml
  format: yaml
  label: ChainChoice Published data API
  slug: chainchoice-io-published-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-published-data-api-openapi.yml
- filename: chainchoice-io-receipts-api-openapi.yml
  format: yaml
  label: ChainChoice Receipts API
  slug: chainchoice-io-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-receipts-api-openapi.yml
- filename: chainchoice-io-recommendations-api-openapi.yml
  format: yaml
  label: ChainChoice Recommendations API
  slug: chainchoice-io-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-recommendations-api-openapi.yml
- filename: chainchoice-io-signed-documents-api-openapi.yml
  format: yaml
  label: ChainChoice Signed documents API
  slug: chainchoice-io-signed-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-signed-documents-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: ChainChoice Authentication
name_suffix: Authentication
oauth_flows: []
overview: ChainChoice secures its APIs with http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ChainChoice
provider_slug: chainchoice-io
scheme_count: 3
schemes:
- bearerFormat: cck_live_<32-hex>
  description: Partner-scoped API key, stored as a SHA-256 hash with a server-side pepper. The key's status is read on every request, so a revoked key fails on its next call. Issued with scopes (`recommend`, `receipts.read`) and a per-minute quota counted separately for each endpoint.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/chainchoice-io-openapi.yml
  type: http
- description: Affiliate-partner token. Token-to-partner-name binding is enforced — a leaked token cannot insert confirmations attributed to another partner.
  name: PartnerBearerAuth
  scheme: bearer
  sources:
  - openapi/chainchoice-io-openapi.yml
  type: http
- description: Admin/auditor token (STATS_TOKEN env). Gates the funnel and audit-log read surfaces.
  name: StatsTokenAuth
  scheme: bearer
  sources:
  - openapi/chainchoice-io-openapi.yml
  type: http
slug: chainchoice-io-authentication
source_filename: chainchoice-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://chainchoice.io/docs#auth (plus openapi/chainchoice-io-openapi.yml)\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: cck_live_<32-hex>\n  description: Partner-scoped API key, stored as a SHA-256 hash with a server-side pepper. The key's status is read\n    on every request, so a revoked key fails on its next call. Issued with scopes (`recommend`, `receipts.read`)\n    and a per-minute quota counted separately for each endpoint.\n  sources:\n  - openapi/chainchoice-io-openapi.yml\n- name: PartnerBearerAuth\n  type: http\n  scheme: bearer\n  description: Affiliate-partner token. Token-to-partner-name binding is enforced — a leaked token cannot insert\n    confirmations attributed to another partner.\n  sources:\n  - openapi/chainchoice-io-openapi.yml\n- name: StatsTokenAuth\n  type: http\n  scheme: bearer\n  description: Admin/auditor token (STATS_TOKEN env).\
  \ Gates the funnel and audit-log read surfaces.\n  sources:\n  - openapi/chainchoice-io-openapi.yml\ndocs: https://chainchoice.io/docs#auth\nkey_issuance: Keys are issued by hand on request to partnerships@chainchoice.io; there is no self-serve issuance.\n  Rotation and revocation by writing to the same address.\nunauthenticated_surface:\n- GET /api/search\n- POST /api/search?mode=handoff\n- GET /api/explorer\n- POST /api/explorer\n- POST /mcp\n- GET /data/rankings.json\n- GET /data/evidence/{category}.json\n- GET /api/v1/imprint\n- GET /api/v1/affiliate-disclosure\n- POST /api/v1/verify\n"
source_yaml_url: https://artifacts.apis.io/chainchoice-io/authentication/chainchoice-io-authentication.yml
summary_line: http · 3 schemes
tags:
- Company
- Cryptocurrency
- Comparison
- Rankings
- Recommendations
- MCP
- Open Data
- Digital Assets
---
