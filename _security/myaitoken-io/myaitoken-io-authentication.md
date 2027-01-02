---
anonymous_access: false
api_key_in: []
api_specs:
- filename: myaitoken-io-billing-api-openapi.yml
  format: yaml
  label: MyAi Network Billing API
  slug: myaitoken-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-billing-api-openapi.yml
- filename: myaitoken-io-confirm-api-openapi.yml
  format: yaml
  label: MyAi Network Confirm API
  slug: myaitoken-io-confirm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-confirm-api-openapi.yml
- filename: myaitoken-io-healthz-api-openapi.yml
  format: yaml
  label: MyAi Network Healthz API
  slug: myaitoken-io-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-healthz-api-openapi.yml
- filename: myaitoken-io-incidents-api-openapi.yml
  format: yaml
  label: MyAi Network Incidents API
  slug: myaitoken-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-incidents-api-openapi.yml
- filename: myaitoken-io-incidents-json-api-openapi.yml
  format: yaml
  label: MyAi Network Incidents.json API
  slug: myaitoken-io-incidents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-incidents-json-api-openapi.yml
- filename: myaitoken-io-inference-api-openapi.yml
  format: yaml
  label: MyAi Network Inference API
  slug: myaitoken-io-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-inference-api-openapi.yml
- filename: myaitoken-io-keys-api-openapi.yml
  format: yaml
  label: MyAi Network Keys API
  slug: myaitoken-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-keys-api-openapi.yml
- filename: myaitoken-io-kyt-infinihash-api-openapi.yml
  format: yaml
  label: MyAi Network KYT (Infinihash) API
  slug: myaitoken-io-kyt-infinihash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-kyt-infinihash-api-openapi.yml
- filename: myaitoken-io-status-infinihash-com-api-openapi.yml
  format: yaml
  label: MyAi Network Status.infinihash.com API
  slug: myaitoken-io-status-infinihash-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-status-infinihash-com-api-openapi.yml
- filename: myaitoken-io-status-json-api-openapi.yml
  format: yaml
  label: MyAi Network Status.json API
  slug: myaitoken-io-status-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-status-json-api-openapi.yml
- filename: myaitoken-io-subscribe-api-openapi.yml
  format: yaml
  label: MyAi Network Subscribe API
  slug: myaitoken-io-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-subscribe-api-openapi.yml
- filename: myaitoken-io-transcription-api-openapi.yml
  format: yaml
  label: MyAi Network Transcription API
  slug: myaitoken-io-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-transcription-api-openapi.yml
- filename: myaitoken-io-unsubscribe-api-openapi.yml
  format: yaml
  label: MyAi Network Unsubscribe API
  slug: myaitoken-io-unsubscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-unsubscribe-api-openapi.yml
- filename: myaitoken-io-chat-completions-api-openapi.yml
  format: yaml
  label: MyAi Network Chat Completions API
  slug: myaitoken-io-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myaitoken-io/openapi/myaitoken-io-chat-completions-api-openapi.yml
auth_types: []
description: Client authenticates by sending the API key as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MyAi Network Authentication
name_suffix: Authentication
oauth_flows: []
overview: MyAi Network declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MyAi Network
provider_slug: myaitoken-io
scheme_count: 1
schemes:
- evidence: '-H "Authorization: Bearer myai-sk-..."'
  header: Authorization
  how_to_obtain: POST https://api.myaitoken.io/v1/keys/auto-issue with JSON body {"machine_id":"my-laptop"} returns an "api_key".
  location: header
  name: Bearer
  type: http-bearer
slug: myaitoken-io-authentication
source_filename: myaitoken-io-authentication.yml
source_heading: Authentication Profile
source_url: https://myaitoken.io/start
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://myaitoken.io/start\nsources:\n- https://myaitoken.io/start\ndescription: Client authenticates by sending the API key as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: '-H \"Authorization: Bearer myai-sk-...\"'\n  location: header\n  header: Authorization\n  how_to_obtain: POST https://api.myaitoken.io/v1/keys/auto-issue with JSON body {\"machine_id\":\"my-laptop\"} returns an \"api_key\".\ndocs: https://myaitoken.io/start\n"
source_yaml_url: https://artifacts.apis.io/myaitoken-io/authentication/myaitoken-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Inference
- OpenAI-Compatible
- GPU
- Transcription
- Speech-to-Text
- Decentralized Compute
---
