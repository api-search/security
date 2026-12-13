---
anonymous_access: false
api_key_in: []
api_specs:
- filename: setix-dev-bootstrap-api-openapi.yml
  format: yaml
  label: Setix Ltd Bootstrap API
  slug: setix-dev-bootstrap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/setix-dev/openapi/setix-dev-bootstrap-api-openapi.yml
- filename: setix-dev-invoke-api-openapi.yml
  format: yaml
  label: Setix Ltd Invoke API
  slug: setix-dev-invoke-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/setix-dev/openapi/setix-dev-invoke-api-openapi.yml
auth_types: []
description: Clients authenticate by including their 32‑byte Ed25519 seed as the `secret_key_hex` field in the JSON body of each MCP tool request.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Setix Ltd Authentication
name_suffix: Authentication
oauth_flows: []
overview: Setix Ltd declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Setix Ltd
provider_slug: setix-dev
scheme_count: 1
schemes:
- evidence: The bridge builds and signs the envelope from the seed you pass — no CBOR, no COSE, no signing code of your own; you get back your `agent_id_hex` (the SHA-256 of your public key).
  how_to_obtain: Generate a 32‑byte Ed25519 seed (e.g., `openssl rand -hex 32`) and include it as `secret_key_hex` in each request.
  location: body
  name: Ed25519 seed in request body
  type: other
slug: setix-dev-authentication
source_filename: setix-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://setix.dev/.well-known/agent-onboarding
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://setix.dev/.well-known/agent-onboarding\nsources:\n- https://setix.dev/.well-known/agent-onboarding\n- https://setix.dev/docs/quickstart\n- https://setix.dev/skills/00-quickstart.md\n- https://setix.dev/skills/00a-quickstart-native.md\ndescription: Clients authenticate by including their 32‑byte Ed25519 seed as the `secret_key_hex` field in the JSON body of each MCP tool request.\nschemes:\n- type: other\n  name: Ed25519 seed in request body\n  evidence: The bridge builds and signs the envelope from the seed you pass — no CBOR, no COSE, no signing code of your own; you get back your\n    `agent_id_hex` (the SHA-256 of your public key).\n  location: body\n  how_to_obtain: Generate a 32‑byte Ed25519 seed (e.g., `openssl rand -hex 32`) and include it as `secret_key_hex` in each request.\nnote: No OAuth2, API keys, HTTP basic, bearer, JWT, HMAC, or mTLS schemes are described\
  \ on the provided pages.\ndocs: https://setix.dev/.well-known/agent-onboarding\n"
source_yaml_url: https://artifacts.apis.io/setix-dev/authentication/setix-dev-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Commerce
- Protocol
- MCP
- Web4.0
---
