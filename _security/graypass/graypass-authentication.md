---
anonymous_access: false
api_key_in: []
api_specs:
- filename: graypass-canonical-api-openapi.yml
  format: yaml
  label: GrayPass Canonical API
  slug: graypass-canonical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graypass/openapi/graypass-canonical-api-openapi.yml
- filename: graypass-public-api-openapi.yml
  format: yaml
  label: GrayPass Public API
  slug: graypass-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graypass/openapi/graypass-public-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: GrayPass Authentication
name_suffix: Authentication
oauth_flows: []
overview: GrayPass secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: GrayPass
provider_slug: graypass
scheme_count: 1
schemes:
- description: Bearer server credential for backend operations, or a scoped short-lived browser token only where the operation permits it.
  docs_text: 'Authenticated server requests carry Authorization: Bearer with a secret credential stored on the backend.'
  name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/graypass-openapi.yml
  - https://app.graypass.org/docs/reference/authentication
  type: http
slug: graypass-authentication
source_filename: graypass-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://app.graypass.org/docs/reference/authentication\ndocs: https://app.graypass.org/docs/reference/authentication\nsummary:\n  types:\n  - http\n  note: Bearer secret credential issued in the Console (per environment, scoped client/server/admin),\n    plus a short-lived, subject- and origin-bound browser client token minted by the customer backend.\n    No OAuth 2.0 / OpenID Connect flow is documented.\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  description: Bearer server credential for backend operations, or a scoped short-lived browser\n    token only where the operation permits it.\n  docs_text: 'Authenticated server requests carry Authorization: Bearer with a secret credential stored\n    on the backend.'\n  sources:\n  - openapi/graypass-openapi.yml\n  - https://app.graypass.org/docs/reference/authentication\ncredential_types:\n- name: Server credential (secret API key)\n  issued_by: Console Integrations\
  \ view; plaintext shown once\n  environments: separate sandbox (test-mode) and live credentials; \"Credentials access resources within\n    their own environment.\"\n  key_modes:\n  - test\n  - live\n  scopes:\n  - name: client\n    description: Restricted key scope; not sufficient for the canonical server operations in this manual,\n      including client-token minting\n  - name: server\n    description: Runtime subject, session, authorization, proof, and outcome operations\n  - name: admin\n    description: Control-plane action/policy and evaluation operations in addition to permitted server\n      work\n  docs: https://app.graypass.org/docs/console/integrations\n- name: Browser client token\n  issued_by: POST /api/v1/client-tokens (create_client_token_api_v1_client_tokens_post), called by the\n    customer backend with a server credential\n  lifetime: ttl_seconds defaults 900 and permits 60-3600\n  binding: one subject and one exact registered browser origin\n  intended_use: Its scoped\
  \ evidence session, safe status, and permitted challenge ceremony\npublic_endpoints:\n- GET /.well-known/graypass-proof-keys.json\n- GET /api/v1/meta\ncredential_introspection: GET /api/v1/credential returns tenant, environment, environment kind, scope,\n  key mode and proof issuer (documented; not called by this pipeline).\nrules:\n- Do not put credentials in query strings or expose a server credential in a browser bundle.\n- Rotating the console HMAC signing secret invalidates outstanding HMAC authorization tokens for the tenant.\n"
source_yaml_url: https://artifacts.apis.io/graypass/authentication/graypass-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Security
- Fraud Prevention
- Behavioral Biometrics
- AI Agents
- Identity
- Authorization
---
