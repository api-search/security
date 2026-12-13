---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wubble-ai-openapi-generated.yml
  format: yaml
  label: Wubble AI API
  slug: wubble-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wubble-ai/openapi/_ae-authored/wubble-ai-openapi-generated.yml
auth_types: []
description: Authentication schemes for Wubble AI API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Wubble AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wubble AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Wubble AI
provider_slug: wubble-ai
scheme_count: 2
schemes:
- evidence: 'Auth model Middleware checks bearer tokens in this order: JWT first, then API key ( wbk_... ).'
  header: Authorization
  how_to_obtain: Create a key via the dashboard route POST https://prod-backup-backend.wubble.ai/api/developer/createApiKey (requires dashboard JWT/session auth). The full key material is returned once at creation time.
  location: header
  name: API Key
  type: http-bearer
- evidence: 'POST /v1/apikeys enforces JWT in route logic and rejects API-key callers with 403 . POST /v1/apikeys Auth: Dashboard JWT only'
  header: Authorization
  how_to_obtain: Obtain a JWT by authenticating to the Wubble dashboard (login flow not detailed on the pages). The JWT is used as a Bearer token for dashboard‑only routes.
  location: header
  name: Dashboard JWT
  type: http-bearer
slug: wubble-ai-authentication
source_filename: wubble-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://wubble.ai/docs/api/authentication
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://wubble.ai/docs/api/authentication\nsources:\n- https://wubble.ai/docs/api/authentication\n- https://wubble.ai/docs/api/keys\n- https://wubble.ai/docs/api/endpoints/platform\n- https://wubble.ai/docs/claude-desktop/get-started\ndescription: Authentication schemes for Wubble AI API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Auth model Middleware checks bearer tokens in this order: JWT first, then API key ( wbk_... ).'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key via the dashboard route POST https://prod-backup-backend.wubble.ai/api/developer/createApiKey (requires dashboard\n    JWT/session auth). The full key material is returned once at creation time.\n- type: http-bearer\n  name: Dashboard JWT\n  evidence: 'POST /v1/apikeys enforces JWT in route logic and rejects API-key callers with 403 . POST /v1/apikeys Auth: Dashboard\
  \ JWT only'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a JWT by authenticating to the Wubble dashboard (login flow not detailed on the pages). The JWT is used as a Bearer token\n    for dashboard‑only routes.\ndocs: https://wubble.ai/docs/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/wubble-ai/authentication/wubble-ai-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Audio
- Generative
- Media
- Software-as-a-Service
---
