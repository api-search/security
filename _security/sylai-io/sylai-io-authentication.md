---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: sylai-io-guardrail-api-openapi.yml
  format: yaml
  label: Syl Guardian Guardrail API
  slug: sylai-io-guardrail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylai-io/openapi/sylai-io-guardrail-api-openapi.yml
- filename: sylai-io-ops-api-openapi.yml
  format: yaml
  label: Syl Guardian Ops API
  slug: sylai-io-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylai-io/openapi/sylai-io-ops-api-openapi.yml
- filename: sylai-io-uploads-api-openapi.yml
  format: yaml
  label: Syl Guardian Uploads API
  slug: sylai-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylai-io/openapi/sylai-io-uploads-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Syl Guardian Authentication
name_suffix: Authentication
oauth_flows: []
overview: Syl Guardian secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Syl Guardian
provider_slug: sylai-io
scheme_count: 2
schemes:
- description: Every request must include your trial API key (sent to your email on signup) in an X-API-Key header — there is no default open access.
  in: header
  name: APIKeyHeader
  obtain: https://sylai.io/guardian
  parameter: X-API-Key
  sources:
  - openapi/sylai-io-openapi.yml
  - https://sylai.io/guardian/docs
  type: apiKey
- description: PUT /v1/uploads/{dataset_id}?token=... is token only — the one-time upload_url returned by POST /v1/uploads carries the token.
  in: query
  name: UploadToken
  parameter: token
  sources:
  - https://sylai.io/guardian/docs
  type: apiKey
slug: sylai-io-authentication
source_filename: sylai-io-authentication.yml
source_heading: Authentication Profile
source_url: openapi/sylai-io-openapi.yml
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://sylai.io/guardian/docs\ndocs: https://sylai.io/guardian/docs\nsources:\n- openapi/sylai-io-openapi.yml\n- https://sylai.io/guardian/docs\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Every request must include your trial API key (sent to your email on signup) in an X-API-Key header — there is no default open access.\n  obtain: https://sylai.io/guardian\n  sources:\n  - openapi/sylai-io-openapi.yml\n  - https://sylai.io/guardian/docs\n- name: UploadToken\n  type: apiKey\n  in: query\n  parameter: token\n  description: PUT /v1/uploads/{dataset_id}?token=... is token only — the one-time upload_url returned by POST /v1/uploads carries the token.\n  sources:\n  - https://sylai.io/guardian/docs\nmcp:\n  endpoint: https://guardian.sylai.io/mcp\n  header: X-API-Key\n  note: Tool listing needs no key; the key is\
  \ checked when a tool is called.\nenv_vars:\n- SYL_GUARDIAN_API_KEY\n"
source_yaml_url: https://artifacts.apis.io/sylai-io/authentication/sylai-io-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Causal Inference
- AI Agents
- Guardrails
- MCP
- Advertising
- Analytics
---
