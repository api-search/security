---
anonymous_access: false
api_key_in: []
api_specs:
- filename: montra-assets-api-openapi.yml
  format: yaml
  label: Montra Assets API
  slug: montra-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/montra/openapi/montra-assets-api-openapi.yml
- filename: montra-datasets-api-openapi.yml
  format: yaml
  label: Montra Datasets API
  slug: montra-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/montra/openapi/montra-datasets-api-openapi.yml
- filename: montra-runs-api-openapi.yml
  format: yaml
  label: Montra Runs API
  slug: montra-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/montra/openapi/montra-runs-api-openapi.yml
- filename: montra-workflows-api-openapi.yml
  format: yaml
  label: Montra Workflows API
  slug: montra-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/montra/openapi/montra-workflows-api-openapi.yml
- filename: montra-workspace-api-openapi.yml
  format: yaml
  label: Montra Workspace API
  slug: montra-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/montra/openapi/montra-workspace-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Montra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Montra secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Montra
provider_slug: montra
scheme_count: 1
schemes:
- description: 'A workspace API key, made in Settings → API Keys and sent as `Authorization: Bearer mk_…`. A live key (`mk_live_`) runs Prod; a test key (`mk_test_`) runs the environment it was made for (Dev, or an added environment). Every run is paid from that workspace''s wallet, so both kinds spend real money.'
  format: Bearer <key>
  header: Authorization
  key_length: prefix (`mk_live_`/`mk_test_`, 8 chars) plus 64 hexadecimal characters
  key_prefixes:
  - mk_live_
  - mk_test_
  name: apiKey
  rotation: Revoke in Settings → API Keys (admins or owner). Revocation is immediate and cannot be undone; the key stays in the list marked Revoked. Make a new key to replace it.
  scheme: bearer
  scope_binding: An API key belongs to exactly one workspace and one of its environments; a call made with it is made in that workspace and environment, and paid from that workspace's wallet.
  sources:
  - openapi/montra-openapi.yml
  - https://montra.com/docs/guides/api-keys
  - https://montra.com/docs/reference/keys-and-environments
  storage: Shown once, when the key is made. Montra stores only the sha256 hash and the first 12 characters of each key.
  type: http
  unauthorized_response:
    causes:
    - missing or not sent as `Bearer mk_…`
    - unknown
    - revoked
    - a key of a workspace that was deleted
    status: 401
    type: unauthorized
slug: montra-authentication
source_filename: montra-authentication.yml
source_heading: Authentication Profile
source_url: openapi/montra-openapi.yml
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://montra.com/docs/guides/api-keys\ndocs: https://montra.com/docs/guides/api-keys\nsources:\n- openapi/montra-openapi.yml\n- https://montra.com/docs/guides/api-keys\n- https://montra.com/docs/reference/keys-and-environments\n- https://montra.com/docs/api-reference/overview\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Bearer <key>'\n  key_prefixes:\n  - mk_live_\n  - mk_test_\n  key_length: prefix (`mk_live_`/`mk_test_`, 8 chars) plus 64 hexadecimal characters\n  storage: 'Shown once, when the key is made. Montra stores only the sha256 hash and the first 12 characters of each key.'\n  rotation: 'Revoke in Settings → API Keys (admins or owner). Revocation is immediate and cannot be undone; the key stays in the list marked Revoked. Make a new key to replace it.'\n  scope_binding: 'An API key belongs to exactly one workspace and one of its environments;\
  \ a call made with it is made in that workspace and environment, and paid from that workspace''s wallet.'\n  description: 'A workspace API key, made in Settings → API Keys and sent as `Authorization: Bearer mk_…`. A live key (`mk_live_`) runs Prod; a test key (`mk_test_`) runs the environment it was made for (Dev, or an added environment). Every run is paid from that workspace''s wallet, so both kinds spend real money.'\n  unauthorized_response:\n    status: 401\n    type: unauthorized\n    causes:\n    - missing or not sent as `Bearer mk_…`\n    - unknown\n    - revoked\n    - a key of a workspace that was deleted\n  sources:\n  - openapi/montra-openapi.yml\n  - https://montra.com/docs/guides/api-keys\n  - https://montra.com/docs/reference/keys-and-environments\nmcp_sign_in:\n  note: 'MCP connections at https://montra.run/api/mcp sign the human in instead of taking an API key; the agent then acts with that person''s role in each approved workspace. This is documented authentication for\
  \ the MCP server, not for /api/v1.'\n  source: https://montra.com/docs/agents/overview\n"
source_yaml_url: https://artifacts.apis.io/montra/authentication/montra-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Generative AI
- Media
- Marketplace
---
