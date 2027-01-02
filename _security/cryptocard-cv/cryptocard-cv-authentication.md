---
anonymous_access: true
api_key_in: []
api_specs:
- filename: cryptocard-cv-cards-api-openapi.yml
  format: yaml
  label: CryptoCard.cv Cards API
  slug: cryptocard-cv-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocard-cv/openapi/cryptocard-cv-cards-api-openapi.yml
- filename: cryptocard-cv-cashback-api-openapi.yml
  format: yaml
  label: CryptoCard.cv Cashback API
  slug: cryptocard-cv-cashback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocard-cv/openapi/cryptocard-cv-cashback-api-openapi.yml
- filename: cryptocard-cv-compare-api-openapi.yml
  format: yaml
  label: CryptoCard.cv Compare API
  slug: cryptocard-cv-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocard-cv/openapi/cryptocard-cv-compare-api-openapi.yml
- filename: cryptocard-cv-countries-api-openapi.yml
  format: yaml
  label: CryptoCard.cv Countries API
  slug: cryptocard-cv-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocard-cv/openapi/cryptocard-cv-countries-api-openapi.yml
- filename: cryptocard-cv-cryptocard-cv-api-api-openapi.yml
  format: yaml
  label: CryptoCard.cv CryptoCard.cv API
  slug: cryptocard-cv-cryptocard-cv-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocard-cv/openapi/cryptocard-cv-cryptocard-cv-api-api-openapi.yml
- filename: cryptocard-cv-data-api-openapi.yml
  format: yaml
  label: CryptoCard.cv Data API
  slug: cryptocard-cv-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocard-cv/openapi/cryptocard-cv-data-api-openapi.yml
- filename: cryptocard-cv-updates-api-openapi.yml
  format: yaml
  label: CryptoCard.cv Updates API
  slug: cryptocard-cv-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocard-cv/openapi/cryptocard-cv-updates-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: CryptoCard.cv Authentication
name_suffix: Authentication
oauth_flows: []
overview: CryptoCard.cv declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: CryptoCard.cv
provider_slug: cryptocard-cv
scheme_count: 1
schemes:
- description: 'No credentials are accepted or required on any GET under https://cryptocard.cv/api/v1 or on the remote MCP endpoint https://cryptocard.cv/mcp. Requests are served to any client, from any origin (Access-Control-Allow-Origin: *). No account, dashboard or key-management surface is published.'
  evidence:
  - quote: 'authentication: None. Read-only; no API key in v1.'
    url: https://cryptocard.cv/api/v1
  - quote: No components.securitySchemes and no security requirement declared.
    url: https://cryptocard.cv/openapi.json
  - quote: 'Remote MCP (Streamable HTTP, stateless, read-only, no key): POST https://cryptocard.cv/mcp.'
    url: https://cryptocard.cv/agents
  type: none
slug: cryptocard-cv-authentication
source_filename: cryptocard-cv-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://cryptocard.cv/api/v1\ndocs: https://cryptocard.cv/agents\nname: CryptoCard.cv API authentication\nsummary: >-\n  The CryptoCard.cv JSON API and remote MCP server are both unauthenticated.\n  No API key, no token, no OAuth flow in v1; every endpoint is read-only and\n  publicly reachable. The discovery index at /api/v1 states this verbatim:\n  \"None. Read-only; no API key in v1.\" The OpenAPI 3.1 contract declares no\n  securitySchemes and no top-level security requirement.\nschemes:\n- type: none\n  description: >-\n    No credentials are accepted or required on any GET under\n    https://cryptocard.cv/api/v1 or on the remote MCP endpoint\n    https://cryptocard.cv/mcp. Requests are served to any client, from any\n    origin (Access-Control-Allow-Origin: *). No account, dashboard or\n    key-management surface is published.\n  evidence:\n  - url: https://cryptocard.cv/api/v1\n    quote: 'authentication: None. Read-only;\
  \ no API key in v1.'\n  - url: https://cryptocard.cv/openapi.json\n    quote: 'No components.securitySchemes and no security requirement declared.'\n  - url: https://cryptocard.cv/agents\n    quote: >-\n      Remote MCP (Streamable HTTP, stateless, read-only, no key): POST\n      https://cryptocard.cv/mcp.\nnotes: >-\n  Because the API is anonymous, there is no per-key scoping, no OAuth\n  scopes artifact, and no credential-rotation guidance to record. CORS is\n  wide open (access-control-allow-origin: *; access-control-allow-methods:\n  GET, OPTIONS), which is consistent with an unauthenticated public read API\n  and confirmed by HEAD https://cryptocard.cv/api/v1 (observed 2026-12-24).\n"
source_yaml_url: https://artifacts.apis.io/cryptocard-cv/authentication/cryptocard-cv-authentication.yml
summary_line: 1 scheme
tags:
- Crypto Cards
- Cryptocurrency
- Payments
- Fintech
- Comparison
- Cashback
- Reviews
- Database
---
