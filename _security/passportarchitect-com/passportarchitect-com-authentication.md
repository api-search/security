---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: passportarchitect-com-countries-api-openapi.yml
  format: yaml
  label: Passport Architect Countries API
  slug: passportarchitect-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportarchitect-com/openapi/passportarchitect-com-countries-api-openapi.yml
- filename: passportarchitect-com-indicators-api-openapi.yml
  format: yaml
  label: Passport Architect Indicators API
  slug: passportarchitect-com-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportarchitect-com/openapi/passportarchitect-com-indicators-api-openapi.yml
- filename: passportarchitect-com-matrix-api-openapi.yml
  format: yaml
  label: Passport Architect Matrix API
  slug: passportarchitect-com-matrix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportarchitect-com/openapi/passportarchitect-com-matrix-api-openapi.yml
- filename: passportarchitect-com-programmes-api-openapi.yml
  format: yaml
  label: Passport Architect Programmes API
  slug: passportarchitect-com-programmes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportarchitect-com/openapi/passportarchitect-com-programmes-api-openapi.yml
- filename: passportarchitect-com-scores-api-openapi.yml
  format: yaml
  label: Passport Architect Scores API
  slug: passportarchitect-com-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportarchitect-com/openapi/passportarchitect-com-scores-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Passport Architect Authentication
name_suffix: Authentication
oauth_flows: []
overview: Passport Architect secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Passport Architect
provider_slug: passportarchitect-com
scheme_count: 1
schemes:
- description: API key passed in the X-API-Key request header. Keys are hashed at rest; the plaintext is shown once at creation and cannot be recovered (per the OpenAPI securityScheme description). A free evaluation key is issued instantly from the Data API page; preview/production developer keys are arranged on request (subscriptions not yet active at the time of writing).
  example_header: 'X-API-Key: YOUR_PREVIEW_API_KEY'
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/passportarchitect-com-openapi.json
  - https://www.passportarchitect.com/data-api.html
  type: apiKey
slug: passportarchitect-com-authentication
source_filename: passportarchitect-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.passportarchitect.com/data-api.html
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.passportarchitect.com/data-api.html\nsources:\n- https://www.passportarchitect.com/data-api.html\n- https://api.passportarchitect.com/v1/openapi.json\n- openapi/passportarchitect-com-openapi.json\ndocs: https://www.passportarchitect.com/data-api.html\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: >-\n    API key passed in the X-API-Key request header. Keys are hashed at rest; the\n    plaintext is shown once at creation and cannot be recovered (per the\n    OpenAPI securityScheme description). A free evaluation key is issued\n    instantly from the Data API page; preview/production developer keys are\n    arranged on request (subscriptions not yet active at the time of writing).\n  example_header: 'X-API-Key: YOUR_PREVIEW_API_KEY'\n  sources:\n  - openapi/passportarchitect-com-openapi.json\n  - https://www.passportarchitect.com/data-api.html\n\
  notes: >-\n  The OpenAPI document itself (GET /v1/openapi.json) is served without a key.\n  The Passport Architect MCP endpoint at https://mcp.passportarchitect.com/mcp\n  is documented as free and no-sign-in: \"Choose No sign-in in Claude, or No\n  authentication in ChatGPT\" (ai-connector.html). Pre-flight observed the MCP\n  endpoint answered 401 to an unauthenticated probe; the docs' own account is\n  that it is reachable without credentials, so the control plane may distinguish\n  between MCP JSON-RPC and other paths.\n"
source_yaml_url: https://artifacts.apis.io/passportarchitect-com/authentication/passportarchitect-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Relocation
- Citizenship
- Residency
- Immigration
- Tax
- Country Intelligence
- MCP
- Data API
- Mobility
---
