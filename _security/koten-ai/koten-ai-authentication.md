---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: koten-ai-admin-api-openapi.yml
  format: yaml
  label: Kōten Admin API
  slug: koten-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koten-ai/openapi/koten-ai-admin-api-openapi.yml
- filename: koten-ai-contracts-api-openapi.yml
  format: yaml
  label: Kōten Contracts API
  slug: koten-ai-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koten-ai/openapi/koten-ai-contracts-api-openapi.yml
- filename: koten-ai-public-api-openapi.yml
  format: yaml
  label: Kōten Public API
  slug: koten-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koten-ai/openapi/koten-ai-public-api-openapi.yml
- filename: koten-ai-tools-api-openapi.yml
  format: yaml
  label: Kōten Tools API
  slug: koten-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koten-ai/openapi/koten-ai-tools-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Kōten Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kōten secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Kōten
provider_slug: koten-ai
scheme_count: 3
schemes:
- description: 'HTTP Basic auth — username/password for humans, the bundled

    web UI, and dev scripts. Used only at the credential

    exchange (POST /v1/auth/session); never sent on subsequent

    requests.'
  name: basicAuth
  scheme: basic
  sources:
  - openapi/koten-ai-zeus-api-openapi.yml
  type: http
- bearerFormat: JWT
  description: 'Bearer token — either a Zeus PAT (`zeus_pat_…`, Phase 7) or

    a signed JWT minted by the operator''s IdP (Phase 7). Used

    only at the credential exchange (POST /v1/auth/session).'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/koten-ai-zeus-api-openapi.yml
  type: http
- description: 'Opaque server-issued session id (`sess_<base64url-256bit>`)

    returned by POST /v1/auth/session. The default authentication

    method for every non-public route. The web UI may instead

    present a `__Host-zeus_session` cookie carrying the same id.'
  in: header
  name: sessionAuth
  parameter: X-Zeus-Session
  sources:
  - openapi/koten-ai-zeus-api-openapi.yml
  type: apiKey
slug: koten-ai-authentication
source_filename: koten-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.koten.ai/zeus/developers/api/authentication/; https://docs.koten.ai/zeus/administrators/security-and-access/;\n  openapi/koten-ai-zeus-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  description: 'HTTP Basic auth — username/password for humans, the bundled\n\n    web UI, and dev scripts. Used only at the credential\n\n    exchange (POST /v1/auth/session); never sent on subsequent\n\n    requests.'\n  sources:\n  - openapi/koten-ai-zeus-api-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'Bearer token — either a Zeus PAT (`zeus_pat_…`, Phase 7) or\n\n    a signed JWT minted by the operator''s IdP (Phase 7). Used\n\n    only at the credential exchange (POST /v1/auth/session).'\n  sources:\n  - openapi/koten-ai-zeus-api-openapi.yml\n- name: sessionAuth\n  type: apiKey\n\
  \  in: header\n  parameter: X-Zeus-Session\n  description: 'Opaque server-issued session id (`sess_<base64url-256bit>`)\n\n    returned by POST /v1/auth/session. The default authentication\n\n    method for every non-public route. The web UI may instead\n\n    present a `__Host-zeus_session` cookie carrying the same id.'\n  sources:\n  - openapi/koten-ai-zeus-api-openapi.yml\ndocs: https://docs.koten.ai/zeus/developers/api/authentication/\nflow: Password (basic) / PAT (Bearer zeus_pat_…) / OIDC JWT -> POST /v1/auth/session -> session_id sent as X-Zeus-Session\n  on V2 tools; POST /v1/auth/tokens mints long-lived PATs.\ncredential_paths:\n- path: Session (basic -> X-Zeus-Session)\n  use: Humans, simple scripts\n- path: PAT (Bearer zeus_pat_…)\n  use: CI / automation\n- path: M2M / OIDC JWT\n  use: Service accounts / agents\nnote: 'Release notes 1.0.0-beta: on the named Python tag, auth is basic, bearer and session; pat and m2m stay off.'\n"
source_yaml_url: https://artifacts.apis.io/koten-ai/authentication/koten-ai-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Artificial Intelligence
- Knowledge Graph
- Search
- Couchbase
- MCP
- SDK
- Self-Hosted
---
