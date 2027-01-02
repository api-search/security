---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mcclipface-com-activity-api-openapi.yml
  format: yaml
  label: McClipFace Activity API
  slug: mcclipface-com-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-activity-api-openapi.yml
- filename: mcclipface-com-deals-api-openapi.yml
  format: yaml
  label: McClipFace Deals API
  slug: mcclipface-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-deals-api-openapi.yml
- filename: mcclipface-com-deeplink-api-openapi.yml
  format: yaml
  label: McClipFace Deeplink API
  slug: mcclipface-com-deeplink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-deeplink-api-openapi.yml
- filename: mcclipface-com-discover-api-openapi.yml
  format: yaml
  label: McClipFace Discover API
  slug: mcclipface-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-discover-api-openapi.yml
- filename: mcclipface-com-guide-api-openapi.yml
  format: yaml
  label: McClipFace Guide API
  slug: mcclipface-com-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-guide-api-openapi.yml
- filename: mcclipface-com-metrics-api-openapi.yml
  format: yaml
  label: McClipFace Metrics API
  slug: mcclipface-com-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-metrics-api-openapi.yml
- filename: mcclipface-com-reports-api-openapi.yml
  format: yaml
  label: McClipFace Reports API
  slug: mcclipface-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-reports-api-openapi.yml
- filename: mcclipface-com-shop-api-openapi.yml
  format: yaml
  label: McClipFace Shop API
  slug: mcclipface-com-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-shop-api-openapi.yml
- filename: mcclipface-com-stats-api-openapi.yml
  format: yaml
  label: McClipFace Stats API
  slug: mcclipface-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-stats-api-openapi.yml
- filename: mcclipface-com-version-api-openapi.yml
  format: yaml
  label: McClipFace Version API
  slug: mcclipface-com-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-version-api-openapi.yml
- filename: mcclipface-com-coupons-api-openapi.yml
  format: yaml
  label: McClipFace Coupons API
  slug: mcclipface-com-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcclipface-com/openapi/mcclipface-com-coupons-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: McClipFace Authentication
name_suffix: Authentication
oauth_flows: []
overview: McClipFace secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: McClipFace
provider_slug: mcclipface-com
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Free email‑verified Bearer key required for REST lookup API endpoints (/api/coupons, /api/deals, /api/shop/proof, /api/deeplink). No key needed for MCP JSON‑RPC endpoints.
  scheme: bearer
  type: http
slug: mcclipface-com-authentication
source_filename: mcclipface-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2027-01-01'\nmethod: searched\nsource: https://mcclipface.com/developers/keys\nschemes:\n  - type: http\n    scheme: bearer\n    bearerFormat: JWT\n    description: \"Free email‑verified Bearer key required for REST lookup API endpoints (/api/coupons, /api/deals, /api/shop/proof, /api/deeplink). No key needed for MCP JSON‑RPC endpoints.\"\n"
source_yaml_url: https://artifacts.apis.io/mcclipface-com/authentication/mcclipface-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Shopping
- Coupons
- Deals
- Price Comparison
- Affiliates
- MCP
---
