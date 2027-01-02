---
anonymous_access: false
api_key_in: []
api_specs:
- filename: precision-algorithms-data-api-markets-api-openapi.yml
  format: yaml
  label: Precision Algorithms Markets API
  slug: precision-algorithms-data-api-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precision-algorithms-data-api/openapi/precision-algorithms-data-api-markets-api-openapi.yml
- filename: precision-algorithms-data-api-mcp-api-openapi.yml
  format: yaml
  label: Precision Algorithms MCP API
  slug: precision-algorithms-data-api-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precision-algorithms-data-api/openapi/precision-algorithms-data-api-mcp-api-openapi.yml
- filename: precision-algorithms-data-api-meta-api-openapi.yml
  format: yaml
  label: Precision Algorithms Meta API
  slug: precision-algorithms-data-api-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precision-algorithms-data-api/openapi/precision-algorithms-data-api-meta-api-openapi.yml
- filename: precision-algorithms-data-api-performance-api-openapi.yml
  format: yaml
  label: Precision Algorithms Performance API
  slug: precision-algorithms-data-api-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precision-algorithms-data-api/openapi/precision-algorithms-data-api-performance-api-openapi.yml
- filename: precision-algorithms-data-api-settled-api-openapi.yml
  format: yaml
  label: Precision Algorithms Settled API
  slug: precision-algorithms-data-api-settled-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precision-algorithms-data-api/openapi/precision-algorithms-data-api-settled-api-openapi.yml
- filename: precision-algorithms-data-api-twins-api-openapi.yml
  format: yaml
  label: Precision Algorithms Twins API
  slug: precision-algorithms-data-api-twins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precision-algorithms-data-api/openapi/precision-algorithms-data-api-twins-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Precision Algorithms Authentication
name_suffix: Authentication
oauth_flows: []
overview: Precision Algorithms declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Precision Algorithms
provider_slug: precision-algorithms-data-api
scheme_count: 1
schemes:
- bearer_format: pa_live_...
  description: 'An API key from Settings, API keys: pa_live_ followed by 64 lowercase hex characters. Send it as Authorization: Bearer pa_live_...'
  header: Authorization
  how_to_obtain: Create a key in Settings, API keys. A paid plan is required to create an API key, and the trial does not include API keys.
  location: header
  name: bearerAuth
  scheme: bearer
  type: http
slug: precision-algorithms-data-api-authentication
source_filename: precision-algorithms-data-api-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://markets.precisionalgorithms.com/api/v1/openapi.json\n- https://markets.precisionalgorithms.com/faq\n- https://markets.precisionalgorithms.com/developers/mcp\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearer_format: pa_live_...\n  location: header\n  header: Authorization\n  description: 'An API key from Settings, API keys: pa_live_ followed by 64 lowercase hex characters. Send it as Authorization: Bearer pa_live_...'\n  how_to_obtain: Create a key in Settings, API keys. A paid plan is required to create an API key, and the trial does not include API keys.\nkeyless_access:\n  documented: true\n  observed_status: 401\n  observed_code: api_key_required\n  checked: '2026-12-24'\n  note: The provider's OpenAPI, server card and llms.txt describe keyless Observer access. On 2026-12-24 keyless GETs of /api/v1/markets, /api/v1/top-traders,\n    /api/v1/incentives and /api/v1/performance all returned\
  \ 401 api_key_required, and the FAQ says only paid plans can create API keys.\noauth:\n  available: false\n  note: The spec mentions MCP OAuth \"when enabled\"; the protected-resource metadata returned 404 on 2026-12-24.\ndocs: https://markets.precisionalgorithms.com/developers/api\n"
source_yaml_url: https://artifacts.apis.io/precision-algorithms-data-api/authentication/precision-algorithms-data-api-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Prediction-Market
- Data API
- AI Integration
- Analytics
- Kalshi
- Polymarket
- MCP
---
