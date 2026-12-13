---
anonymous_access: false
api_key_in: []
api_specs:
- filename: supero-dev-openapi-generated.yml
  format: yaml
  label: Supero API
  slug: supero-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supero-dev/openapi/_ae-authored/supero-dev-openapi-generated.yml
auth_types: []
description: 'Supero API authentication supports two methods: a JWT Bearer token sent in the Authorization header and an API key sent in the X-API-Key header.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Supero Authentication
name_suffix: Authentication
oauth_flows: []
overview: Supero declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Supero
provider_slug: supero-dev
scheme_count: 2
schemes:
- evidence: Bearer JWT — obtained from POST /api/v1/auth/login.
  header: Authorization
  how_to_obtain: POST https://api.supero.dev/api/v1/auth/login with email, password, and optional domain/project/tenant returns an access_token.
  location: header
  name: JWT
  type: http-bearer
- evidence: API key (X-API-Key header) — a long-lived opaque secret starting with ak_, minted per domain.
  header: X-API-Key
  how_to_obtain: Mint via POST https://api.supero.dev/api/v1/domains/{domain}/api-key using a logged‑in JWT access token.
  location: header
  name: API key
  type: apiKey
slug: supero-dev-authentication
source_filename: supero-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.supero.dev/developers/api-reference/authentication/
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.supero.dev/developers/api-reference/authentication/\nsources:\n- https://docs.supero.dev/developers/api-reference/authentication/\n- https://docs.supero.dev/developers/api-reference/authentication/\n- https://docs.supero.dev/articles/agent-with-no-credentials/\n- https://docs.supero.dev/developers/mcp/build-an-app/\ndescription: 'Supero API authentication supports two methods: a JWT Bearer token sent in the Authorization header and an API key sent in the X-API-Key\n  header.'\nschemes:\n- type: http-bearer\n  name: JWT\n  evidence: Bearer JWT — obtained from POST /api/v1/auth/login.\n  location: header\n  header: Authorization\n  how_to_obtain: POST https://api.supero.dev/api/v1/auth/login with email, password, and optional domain/project/tenant returns an access_token.\n- type: apiKey\n  name: API key\n  evidence: API key (X-API-Key header) — a long-lived opaque secret\
  \ starting with ak_, minted per domain.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Mint via POST https://api.supero.dev/api/v1/domains/{domain}/api-key using a logged‑in JWT access token.\nnote: No OAuth2 flows are documented for Supero; authentication is performed via the two schemes above.\ndocs: https://docs.supero.dev/developers/api-reference/authentication/\n"
source_yaml_url: https://artifacts.apis.io/supero-dev/authentication/supero-dev-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Platform
- Multi-Tenant
- Backend
- Developers
---
