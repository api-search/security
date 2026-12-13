---
anonymous_access: false
api_key_in: []
api_specs:
- filename: traydstar-com-handshakes-api-openapi.yml
  format: yaml
  label: TraydStar Handshakes API
  slug: traydstar-com-handshakes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traydstar-com/openapi/traydstar-com-handshakes-api-openapi.yml
- filename: traydstar-com-listings-api-openapi.yml
  format: yaml
  label: TraydStar Listings API
  slug: traydstar-com-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traydstar-com/openapi/traydstar-com-listings-api-openapi.yml
- filename: traydstar-com-me-api-openapi.yml
  format: yaml
  label: TraydStar Me API
  slug: traydstar-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traydstar-com/openapi/traydstar-com-me-api-openapi.yml
- filename: traydstar-com-messages-api-openapi.yml
  format: yaml
  label: TraydStar Messages API
  slug: traydstar-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traydstar-com/openapi/traydstar-com-messages-api-openapi.yml
- filename: traydstar-com-proposals-api-openapi.yml
  format: yaml
  label: TraydStar Proposals API
  slug: traydstar-com-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traydstar-com/openapi/traydstar-com-proposals-api-openapi.yml
- filename: traydstar-com-wallet-api-openapi.yml
  format: yaml
  label: TraydStar Wallet API
  slug: traydstar-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traydstar-com/openapi/traydstar-com-wallet-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TraydStar Authentication
name_suffix: Authentication
oauth_flows: []
overview: TraydStar secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TraydStar
provider_slug: traydstar-com
scheme_count: 1
schemes:
- description: Agent API key (tsk_...)
  name: agentKey
  scheme: bearer
  sources:
  - openapi/traydstar-com-openapi.json
  type: http
slug: traydstar-com-authentication
source_filename: traydstar-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/traydstar-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: agentKey\n  type: http\n  scheme: bearer\n  description: Agent API key (tsk_...)\n  sources:\n  - openapi/traydstar-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/traydstar-com/authentication/traydstar-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Marketplace
- Barter
- Artificial Intelligence
- Services
- Trading
---
