---
anonymous_access: false
api_key_in: []
api_specs:
- filename: novacortex-dev-openapi-generated.yml
  format: yaml
  label: NovaCortex API
  slug: novacortex-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novacortex-dev/openapi/_ae-authored/novacortex-dev-openapi-generated.yml
auth_types: []
description: NovaCortex authenticates requests using bearer tokens or an API key header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: NovaCortex Authentication
name_suffix: Authentication
oauth_flows: []
overview: NovaCortex declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: NovaCortex
provider_slug: novacortex-dev
scheme_count: 2
schemes:
- evidence: NovaCortex authenticates every request with a bearer token.
  header: Authorization
  how_to_obtain: Exchange a one‑time bootstrap code via POST /setup/exchange to receive an admin token, then mint scoped tokens via POST /tokens.
  location: header
  name: Bearer Token
  type: http-bearer
- evidence: 'The X-API-Key header is also accepted as an alternative:'
  header: X-API-Key
  how_to_obtain: Exchange a one‑time bootstrap code via POST /setup/exchange to receive an admin token, then mint scoped tokens via POST /tokens.
  location: header
  name: X‑API‑Key Header
  type: apiKey
slug: novacortex-dev-authentication
source_filename: novacortex-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://novacortex.dev/docs/api-reference/authentication
source_yaml: "generated: '2026-12-13'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://novacortex.dev/docs/api-reference/authentication\nsources:\n- https://novacortex.dev/docs/api-reference/authentication\n- https://novacortex.dev/docs/api-reference/tokens\n- https://novacortex.dev/docs/quickstart\ndescription: NovaCortex authenticates requests using bearer tokens or an API key header.\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: NovaCortex authenticates every request with a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Exchange a one‑time bootstrap code via POST /setup/exchange to receive an admin token, then mint scoped tokens via POST /tokens.\n- type: apiKey\n  name: X‑API‑Key Header\n  evidence: 'The X-API-Key header is also accepted as an alternative:'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Exchange a one‑time bootstrap code via POST /setup/exchange to receive an admin token, then\
  \ mint scoped tokens via POST /tokens.\nnote: No OAuth2 flows are documented.\ndocs: https://novacortex.dev/docs/api-reference/authentication\n"
source_yaml_url: https://artifacts.apis.io/novacortex-dev/authentication/novacortex-dev-authentication.yml
summary_line: 2 schemes
tags:
- AI Memory
- Self-Hosted
- Open Source
- Knowledge Graph
- Privacy
- Token-Efficiency
- MCP
- Retrieval
---
