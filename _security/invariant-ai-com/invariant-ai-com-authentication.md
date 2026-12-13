---
anonymous_access: false
api_key_in: []
api_specs:
- filename: invariant-ai-com-catalog-api-openapi.yml
  format: yaml
  label: Invariant AI Catalog API
  slug: invariant-ai-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-catalog-api-openapi.yml
- filename: invariant-ai-com-enrich-api-openapi.yml
  format: yaml
  label: Invariant AI Enrich API
  slug: invariant-ai-com-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-enrich-api-openapi.yml
- filename: invariant-ai-com-fetch-api-openapi.yml
  format: yaml
  label: Invariant AI Fetch API
  slug: invariant-ai-com-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-fetch-api-openapi.yml
- filename: invariant-ai-com-field-requests-api-openapi.yml
  format: yaml
  label: Invariant AI Field Requests API
  slug: invariant-ai-com-field-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-field-requests-api-openapi.yml
- filename: invariant-ai-com-geocode-api-openapi.yml
  format: yaml
  label: Invariant AI Geocode API
  slug: invariant-ai-com-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-geocode-api-openapi.yml
- filename: invariant-ai-com-health-api-openapi.yml
  format: yaml
  label: Invariant AI Health API
  slug: invariant-ai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-health-api-openapi.yml
- filename: invariant-ai-com-keys-api-openapi.yml
  format: yaml
  label: Invariant AI Keys API
  slug: invariant-ai-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-keys-api-openapi.yml
- filename: invariant-ai-com-marine-api-openapi.yml
  format: yaml
  label: Invariant AI Marine API
  slug: invariant-ai-com-marine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-marine-api-openapi.yml
- filename: invariant-ai-com-mcp-api-openapi.yml
  format: yaml
  label: Invariant AI MCP API
  slug: invariant-ai-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-mcp-api-openapi.yml
- filename: invariant-ai-com-permits-api-openapi.yml
  format: yaml
  label: Invariant AI Permits API
  slug: invariant-ai-com-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-permits-api-openapi.yml
- filename: invariant-ai-com-proximity-api-openapi.yml
  format: yaml
  label: Invariant AI Proximity API
  slug: invariant-ai-com-proximity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-proximity-api-openapi.yml
auth_types: []
description: Send your API key on every request that reads data.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Invariant AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Invariant AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Invariant AI
provider_slug: invariant-ai-com
scheme_count: 2
schemes:
- evidence: 'Use the `X-API-Key` header:'
  header: X-API-Key
  how_to_obtain: Confirm your email, receive a 6‑digit code, and create a key via the `/v1/keys` endpoint; the key is shown once and must be stored by the client.
  location: header
  name: X-API-Key
  type: apiKey
- evidence: '`Authorization: Bearer <key>` works too.'
  header: Authorization
  how_to_obtain: Confirm your email, receive a 6‑digit code, and create a key via the `/v1/keys` endpoint; the key is shown once and can be sent as a Bearer token.
  location: header
  name: Authorization
  type: http-bearer
slug: invariant-ai-com-authentication
source_filename: invariant-ai-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.invariant-ai.com/authentication.md
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.invariant-ai.com/authentication.md\nsources:\n- https://docs.invariant-ai.com/authentication.md\n- https://docs.invariant-ai.com/get-api-key.md\n- https://docs.invariant-ai.com/api/keys.md\n- https://docs.invariant-ai.com/api/key-me.md\ndescription: Send your API key on every request that reads data.\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Use the `X-API-Key` header:'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Confirm your email, receive a 6‑digit code, and create a key via the `/v1/keys` endpoint; the key is shown once and must be stored\n    by the client.\n- type: http-bearer\n  name: Authorization\n  evidence: '`Authorization: Bearer <key>` works too.'\n  location: header\n  header: Authorization\n  how_to_obtain: Confirm your email, receive a 6‑digit code, and create a key via the `/v1/keys` endpoint; the key is shown once and\
  \ can be sent\n    as a Bearer token.\ndocs: https://docs.invariant-ai.com/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/invariant-ai-com/authentication/invariant-ai-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Data
- Geospatial
- Infrastructure
---
