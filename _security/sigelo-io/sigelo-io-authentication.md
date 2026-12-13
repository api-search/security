---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sigelo-io-agent-api-openapi.yml
  format: yaml
  label: sigelo Agent API
  slug: sigelo-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigelo-io/openapi/sigelo-io-agent-api-openapi.yml
- filename: sigelo-io-approval-api-openapi.yml
  format: yaml
  label: sigelo Approval API
  slug: sigelo-io-approval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigelo-io/openapi/sigelo-io-approval-api-openapi.yml
- filename: sigelo-io-delegation-api-openapi.yml
  format: yaml
  label: sigelo Delegation API
  slug: sigelo-io-delegation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigelo-io/openapi/sigelo-io-delegation-api-openapi.yml
- filename: sigelo-io-owner-api-openapi.yml
  format: yaml
  label: sigelo Owner API
  slug: sigelo-io-owner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigelo-io/openapi/sigelo-io-owner-api-openapi.yml
- filename: sigelo-io-read-api-openapi.yml
  format: yaml
  label: sigelo Read API
  slug: sigelo-io-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigelo-io/openapi/sigelo-io-read-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: sigelo Authentication
name_suffix: Authentication
oauth_flows: []
overview: sigelo secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: sigelo
provider_slug: sigelo-io
scheme_count: 1
schemes:
- description: 'The agent''s token (64 hex characters from `sigelo-spend token new` or `/delegate`),

    sent as `Authorization: Bearer <token>` — the prefix `Bearer ` exactly, case-sensitive.

    The keeper stores only its SHA-256. A missing, unknown and revoked token get the same

    answer on every route: 401, `code: token`.'
  name: bearer
  scheme: bearer
  sources:
  - openapi/sigelo-io-openapi.yaml
  type: http
slug: sigelo-io-authentication
source_filename: sigelo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/sigelo-io-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: |-\n    The agent's token (64 hex characters from `sigelo-spend token new` or `/delegate`),\n    sent as `Authorization: Bearer <token>` — the prefix `Bearer ` exactly, case-sensitive.\n    The keeper stores only its SHA-256. A missing, unknown and revoked token get the same\n    answer on every route: 401, `code: token`.\n  sources:\n  - openapi/sigelo-io-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/sigelo-io/authentication/sigelo-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Identity
- Open Source
- Decentralized
- Agents
---
