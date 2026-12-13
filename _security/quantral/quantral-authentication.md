---
anonymous_access: false
api_key_in: []
api_specs:
- filename: quantral-agent-api-openapi.yml
  format: yaml
  label: Quantral Agent API
  slug: quantral-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-agent-api-openapi.yml
- filename: quantral-authors-api-openapi.yml
  format: yaml
  label: Quantral Authors API
  slug: quantral-authors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-authors-api-openapi.yml
- filename: quantral-companies-api-openapi.yml
  format: yaml
  label: Quantral Companies API
  slug: quantral-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-companies-api-openapi.yml
- filename: quantral-events-api-openapi.yml
  format: yaml
  label: Quantral Events API
  slug: quantral-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-events-api-openapi.yml
- filename: quantral-industries-api-openapi.yml
  format: yaml
  label: Quantral Industries API
  slug: quantral-industries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-industries-api-openapi.yml
- filename: quantral-me-api-openapi.yml
  format: yaml
  label: Quantral Me API
  slug: quantral-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-me-api-openapi.yml
- filename: quantral-signals-api-openapi.yml
  format: yaml
  label: Quantral Signals API
  slug: quantral-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-signals-api-openapi.yml
- filename: quantral-stories-api-openapi.yml
  format: yaml
  label: Quantral Stories API
  slug: quantral-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-stories-api-openapi.yml
auth_types: []
description: Clients authenticate by providing an API key as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Quantral Authentication
name_suffix: Authentication
oauth_flows: []
overview: Quantral declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Quantral
provider_slug: quantral
scheme_count: 3
schemes:
- evidence: 'create an API key on your account page and send it as Authorization: Bearer . The same key works with the REST API'
  evidence_api: 'Send it on every request as Authorization: Bearer . Keys need an active trial or subscription to create. Each account can hold 5 keys.'
  header: Authorization
  how_to_obtain: Create an API key on your Quantral account page.
  key_prefix: qtl_live_
  location: header
  name: API Key
  type: http-bearer
- applies_to: https://app.quantral.com/api/mcp
  evidence: 'https://app.quantral.com/api/auth/.well-known/oauth-protected-resource (200): authorization_servers https://app.quantral.com, scopes openid profile email offline_access'
  location: header
  name: MCP OAuth (protected resource)
  type: oauth2
- evidence: 'OpenAPI info.description: "Without a key, agents can pay per call in USDC on Base over x402 ... Each operation''s x-price-usd gives its price."'
  name: x402 pay-per-call
  source: https://app.quantral.com/api/v1/openapi.json
  type: x402
slug: quantral-authentication
source_filename: quantral-authentication.yml
source_heading: Authentication Profile
source_url: https://app.quantral.com/connect
source_yaml: "generated: '2026-12-11'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://app.quantral.com/connect\nsources:\n- https://app.quantral.com/connect\n- https://app.quantral.com/docs/api\ndescription: Clients authenticate by providing an API key as a Bearer token in the\n  Authorization header.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'create an API key on your account page and send it as Authorization:\n    Bearer . The same key works with the REST API'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key on your Quantral account page.\n  key_prefix: qtl_live_\n  evidence_api: 'Send it on every request as Authorization: Bearer . Keys need an\n    active trial or subscription to create. Each account can hold 5 keys.'\n- type: oauth2\n  name: MCP OAuth (protected resource)\n  location: header\n  evidence: 'https://app.quantral.com/api/auth/.well-known/oauth-protected-resource\n    (200): authorization_servers\
  \ https://app.quantral.com, scopes openid profile email\n    offline_access'\n  applies_to: https://app.quantral.com/api/mcp\n- type: x402\n  name: x402 pay-per-call\n  evidence: 'OpenAPI info.description: \"Without a key, agents can pay per call in\n    USDC on Base over x402 ... Each operation''s x-price-usd gives its price.\"'\n  source: https://app.quantral.com/api/v1/openapi.json\ndocs: https://app.quantral.com/docs/api\n"
source_yaml_url: https://artifacts.apis.io/quantral/authentication/quantral-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Finance
- Data
- Analytics
- Artificial Intelligence
---
