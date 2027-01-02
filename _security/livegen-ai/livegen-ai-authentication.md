---
anonymous_access: false
api_key_in: []
api_specs:
- filename: livegen-ai-openapi-generated.yml
  format: yaml
  label: LiveGen API
  slug: livegen-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livegen-ai/openapi/_ae-authored/livegen-ai-openapi-generated.yml
auth_types: []
description: 'LiveGen uses two credential types: a secret key for server‑side calls and short‑lived client tokens for browser calls.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: LiveGen Authentication
name_suffix: Authentication
oauth_flows: []
overview: LiveGen declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: LiveGen
provider_slug: livegen-ai
scheme_count: 4
schemes:
- evidence: 'Send the key as a bearer token:'
  header: Authorization
  how_to_obtain: Create a secret key in the LiveGen console under API keys.
  location: header
  name: Authorization
  type: http-bearer
- evidence: 'X-Api-Key: lg_live_… is accepted as well, if your HTTP client makes custom authorization headers awkward.'
  header: X-Api-Key
  how_to_obtain: Create a secret key in the LiveGen console under API keys.
  location: header
  name: X-Api-Key
  type: apiKey
- evidence: 'If you call the client endpoints directly, send it as X-Api-Key: lgt_… or Authorization: Bearer lgt_….'
  header: Authorization
  how_to_obtain: Mint a client token via POST /v1/realtime/tokens using a secret key.
  location: header
  name: Authorization
  type: http-bearer
- evidence: 'If you call the client endpoints directly, send it as X-Api-Key: lgt_… or Authorization: Bearer lgt_….'
  header: X-Api-Key
  how_to_obtain: Mint a client token via POST /v1/realtime/tokens using a secret key.
  location: header
  name: X-Api-Key
  type: apiKey
slug: livegen-ai-authentication
source_filename: livegen-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://livegen.ai/developers/docs/authentication
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://livegen.ai/developers/docs/authentication\nsources:\n- https://livegen.ai/developers/docs/authentication\n- https://livegen.ai/developers/docs/api-reference/realtime-tokens\n- https://livegen.ai/developers/docs/quickstart\ndescription: 'LiveGen uses two credential types: a secret key for server‑side calls and short‑lived client tokens for browser calls.'\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'Send the key as a bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a secret key in the LiveGen console under API keys.\n- type: apiKey\n  name: X-Api-Key\n  evidence: 'X-Api-Key: lg_live_… is accepted as well, if your HTTP client makes custom authorization headers awkward.'\n  location: header\n  header: X-Api-Key\n  how_to_obtain: Create a secret key in the LiveGen console under API keys.\n- type: http-bearer\n  name:\
  \ Authorization\n  evidence: 'If you call the client endpoints directly, send it as X-Api-Key: lgt_… or Authorization: Bearer lgt_….'\n  location: header\n  header: Authorization\n  how_to_obtain: Mint a client token via POST /v1/realtime/tokens using a secret key.\n- type: apiKey\n  name: X-Api-Key\n  evidence: 'If you call the client endpoints directly, send it as X-Api-Key: lgt_… or Authorization: Bearer lgt_….'\n  location: header\n  header: X-Api-Key\n  how_to_obtain: Mint a client token via POST /v1/realtime/tokens using a secret key.\nnote: LiveGen does not use OAuth flows.\ndocs: https://livegen.ai/developers/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/livegen-ai/authentication/livegen-ai-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Artificial Intelligence
- Video
- Streaming
- Web SDK
- Real-Time
---
