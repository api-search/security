---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: smstunnel-io-account-api-openapi.yml
  format: yaml
  label: SMSTunnel Account API
  slug: smstunnel-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-account-api-openapi.yml
- filename: smstunnel-io-other-tools-formats-api-openapi.yml
  format: yaml
  label: SMSTunnel Other tools' formats API
  slug: smstunnel-io-other-tools-formats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-other-tools-formats-api-openapi.yml
- filename: smstunnel-io-phones-api-openapi.yml
  format: yaml
  label: SMSTunnel Phones API
  slug: smstunnel-io-phones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-phones-api-openapi.yml
- filename: smstunnel-io-received-texts-api-openapi.yml
  format: yaml
  label: SMSTunnel Received texts API
  slug: smstunnel-io-received-texts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-received-texts-api-openapi.yml
- filename: smstunnel-io-scheduled-texts-api-openapi.yml
  format: yaml
  label: SMSTunnel Scheduled texts API
  slug: smstunnel-io-scheduled-texts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-scheduled-texts-api-openapi.yml
- filename: smstunnel-io-texts-api-openapi.yml
  format: yaml
  label: SMSTunnel Texts API
  slug: smstunnel-io-texts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-texts-api-openapi.yml
- filename: smstunnel-io-twilio-compatible-api-openapi.yml
  format: yaml
  label: SMSTunnel Twilio Compatible API
  slug: smstunnel-io-twilio-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-twilio-compatible-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: SMSTunnel Authentication
name_suffix: Authentication
oauth_flows: []
overview: SMSTunnel secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SMSTunnel
provider_slug: smstunnel-io
scheme_count: 3
schemes:
- description: Your API key (`sk_live_…`). When present, it wins over `Authorization`.
  in: header
  name: ApiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/smstunnel-io-openapi.json
  type: apiKey
- bearerFormat: sk_live_…
  description: Your API key as a bearer token.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/smstunnel-io-openapi.json
  type: http
- description: HTTP Basic with your API key as the **password**; the user name is ignored (on the Twilio-compatible routes, your Account SID). The key as the user name with an empty password also works.
  name: BasicAuth
  scheme: basic
  sources:
  - openapi/smstunnel-io-openapi.json
  type: http
slug: smstunnel-io-authentication
source_filename: smstunnel-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/smstunnel-io-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Your API key (`sk_live_…`). When present, it wins over `Authorization`.\n  sources:\n  - openapi/smstunnel-io-openapi.json\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: sk_live_…\n  description: Your API key as a bearer token.\n  sources:\n  - openapi/smstunnel-io-openapi.json\n- name: BasicAuth\n  type: http\n  scheme: basic\n  description: HTTP Basic with your API key as the **password**; the user name is ignored (on\n    the Twilio-compatible routes, your Account SID). The key as the user name with an empty\n    password also works.\n  sources:\n  - openapi/smstunnel-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/smstunnel-io/authentication/smstunnel-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- SMS
- Messaging
- Encryption
- Free Tier
- Company
---
