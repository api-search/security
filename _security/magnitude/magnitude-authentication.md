---
anonymous_access: true
api_key_in: []
api_specs:
- filename: magnitude-anthropic-api-openapi.yml
  format: yaml
  label: Magnitude Anthropic API
  slug: magnitude-anthropic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-anthropic-api-openapi.yml
- filename: magnitude-candidates-api-openapi.yml
  format: yaml
  label: Magnitude Candidates API
  slug: magnitude-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-candidates-api-openapi.yml
- filename: magnitude-chat-api-openapi.yml
  format: yaml
  label: Magnitude Chat API
  slug: magnitude-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-chat-api-openapi.yml
- filename: magnitude-downloads-api-openapi.yml
  format: yaml
  label: Magnitude Downloads API
  slug: magnitude-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-downloads-api-openapi.yml
- filename: magnitude-explore-api-openapi.yml
  format: yaml
  label: Magnitude Explore API
  slug: magnitude-explore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-explore-api-openapi.yml
- filename: magnitude-hugging-face-api-openapi.yml
  format: yaml
  label: Magnitude Hugging Face API
  slug: magnitude-hugging-face-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-hugging-face-api-openapi.yml
- filename: magnitude-inference-api-openapi.yml
  format: yaml
  label: Magnitude Inference API
  slug: magnitude-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-inference-api-openapi.yml
- filename: magnitude-local-models-api-openapi.yml
  format: yaml
  label: Magnitude Local Models API
  slug: magnitude-local-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-local-models-api-openapi.yml
- filename: magnitude-models-api-openapi.yml
  format: yaml
  label: Magnitude Models API
  slug: magnitude-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-models-api-openapi.yml
- filename: magnitude-system-api-openapi.yml
  format: yaml
  label: Magnitude System API
  slug: magnitude-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-system-api-openapi.yml
auth_types:
- none
- http-bearer
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Magnitude Authentication
name_suffix: Authentication
oauth_flows: []
overview: Magnitude secures its APIs with none, http-bearer, and apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Magnitude
provider_slug: magnitude
scheme_count: 3
schemes:
- description: Requests from the computer running Magnitude (and through an SSH tunnel or mirrored WSL networking) need no key.
  name: localNoAuth
  sources:
  - https://docs.magnitude.dev/api/overview
  - https://docs.magnitude.dev/api/network-access
  type: none
- description: 'With Network access on, other devices send the server''s API key as `Authorization: Bearer KEY`. The key is shown/regenerated in Settings or set via `network.apiKey`; in Docker it is the container''s network key printed on first start.'
  name: networkBearer
  scheme: bearer
  sources:
  - https://docs.magnitude.dev/api/overview
  type: http
- description: 'Alternative to the Bearer header - `x-api-key: KEY` with the same server API key.'
  header: x-api-key
  in: header
  name: networkApiKey
  sources:
  - https://docs.magnitude.dev/api/overview
  type: apiKey
slug: magnitude-authentication
source_filename: magnitude-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.magnitude.dev/api/overview\ndocs: https://docs.magnitude.dev/api/network-access\nsummary:\n  types: [none, http-bearer, apiKey]\n  note: The OpenAPI declares no securitySchemes. The docs state that callers on the same computer need no key (\"None required. If the client insists on a value, any value works.\"), while other devices send the server's configured API key.\nschemes:\n- name: localNoAuth\n  type: none\n  description: Requests from the computer running Magnitude (and through an SSH tunnel or mirrored WSL networking) need no key.\n  sources: [https://docs.magnitude.dev/api/overview, https://docs.magnitude.dev/api/network-access]\n- name: networkBearer\n  type: http\n  scheme: bearer\n  description: 'With Network access on, other devices send the server''s API key as `Authorization: Bearer KEY`. The key is shown/regenerated in Settings or set via `network.apiKey`; in Docker it is the container''s network\
  \ key printed on first start.'\n  sources: [https://docs.magnitude.dev/api/overview]\n- name: networkApiKey\n  type: apiKey\n  in: header\n  header: x-api-key\n  description: 'Alternative to the Bearer header - `x-api-key: KEY` with the same server API key.'\n  sources: [https://docs.magnitude.dev/api/overview]\nerrors:\n  missing_or_changed_key: 401\n  disallowed_host: 421 Invalid Host header\n"
source_yaml_url: https://artifacts.apis.io/magnitude/authentication/magnitude-authentication.yml
summary_line: none/http-bearer/apiKey · 3 schemes
tags:
- Company
- Artificial Intelligence
- Local Inference
- Open Source
- Large Language Models
- Developer Tools
- CLI
- OpenAI Compatible
---
