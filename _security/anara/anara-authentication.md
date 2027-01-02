---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: anara-account-api-openapi.yml
  format: yaml
  label: Anara Account API
  slug: anara-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anara/openapi/anara-account-api-openapi.yml
- filename: anara-health-api-openapi.yml
  format: yaml
  label: Anara Health API
  slug: anara-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anara/openapi/anara-health-api-openapi.yml
- filename: anara-keys-api-openapi.yml
  format: yaml
  label: Anara Keys API
  slug: anara-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anara/openapi/anara-keys-api-openapi.yml
- filename: anara-papers-api-openapi.yml
  format: yaml
  label: Anara Papers API
  slug: anara-papers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anara/openapi/anara-papers-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Anara Authentication
name_suffix: Authentication
oauth_flows: []
overview: Anara secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Anara
provider_slug: anara
scheme_count: 2
schemes:
- header_example: 'Authorization: Bearer $ANARA_API_KEY'
  name: bearer
  scheme: Bearer
  sources:
  - openapi/anara-openapi.yml
  - https://docs.anara.com/api
  type: http
- in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/anara-openapi.yml
  - https://docs.anara.com/api
  type: apiKey
slug: anara-authentication
source_filename: anara-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://docs.anara.com/api/keys\ndocs: https://docs.anara.com/api\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  key_prefix: ana_live_\nschemes:\n- name: bearer\n  type: http\n  scheme: Bearer\n  header_example: 'Authorization: Bearer $ANARA_API_KEY'\n  sources:\n  - openapi/anara-openapi.yml\n  - https://docs.anara.com/api\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/anara-openapi.yml\n  - https://docs.anara.com/api\nkey_management:\n  issued_in: https://platform.anara.com/keys\n  ownership: Keys belong to a workspace. Workspace owners and admins create and revoke them in the console.\n  shown_once: The full key is shown once, at creation. After that the console shows only the prefix.\n  environments: Preview keys belong to the preview environment and do not authenticate against the production API.\n  inspect_operation: keys.current\n  revoke_operation:\
  \ keys.revokeCurrent\n  revocation: Revocation takes effect at once. Every later request with that key answers `401` with the message `API key revoked`.\nkey_scopes:\n  note: Scopes are attached to API keys (not OAuth). Calling an endpoint outside the key's scopes answers `403 InsufficientScope`.\n  scopes:\n  - name: papers\n    grants: '`/v1/search`, `/v1/search/total`, and `/v1/resolve`'\n  - name: pdf\n    grants: No public endpoint uses this scope today.\nfailures:\n  '401': A missing, unknown, or revoked key answers `401`.\n  '403': A key without the scope for the product answers `403`.\n"
source_yaml_url: https://artifacts.apis.io/anara/authentication/anara-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Artificial Intelligence
- Research
- Academic Literature
- Citations
- Science
- Knowledge Management
- MCP
---
