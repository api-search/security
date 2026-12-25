---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: cbgc-io-account-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Account API
  slug: cbgc-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-account-api-openapi.yml
- filename: cbgc-io-checks-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Checks API
  slug: cbgc-io-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-checks-api-openapi.yml
- filename: cbgc-io-clients-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Clients API
  slug: cbgc-io-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-clients-api-openapi.yml
- filename: cbgc-io-connect-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Connect API
  slug: cbgc-io-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-connect-api-openapi.yml
- filename: cbgc-io-products-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Products API
  slug: cbgc-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-products-api-openapi.yml
- filename: cbgc-io-settings-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Settings API
  slug: cbgc-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-settings-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Christian Background Checks Partner API Authentication
name_suffix: Authentication
oauth_flows: []
overview: Christian Background Checks Partner API secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Christian Background Checks Partner API
provider_slug: cbgc-io
scheme_count: 2
schemes:
- description: Your API key (`pk_live_...` in production, `pk_test_...` in test) in the `X-Api-Key` header.
  in: header
  name: ApiKey
  parameter: X-Api-Key
  sources:
  - openapi/cbgc-io-openapi.yml
  type: apiKey
- bearerFormat: API key
  description: 'Alternatively, the same API key as a bearer token: `Authorization: Bearer <key>`.'
  name: Bearer
  scheme: bearer
  sources:
  - openapi/cbgc-io-openapi.yml
  type: http
slug: cbgc-io-authentication
source_filename: cbgc-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://partners.cbgc.io/docs/guide.md\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: Your API key (`pk_live_...` in production, `pk_test_...` in test) in the `X-Api-Key` header.\n  sources:\n  - openapi/cbgc-io-openapi.yml\n- name: Bearer\n  type: http\n  scheme: bearer\n  bearerFormat: API key\n  description: 'Alternatively, the same API key as a bearer token: `Authorization: Bearer <key>`.'\n  sources:\n  - openapi/cbgc-io-openapi.yml\ndocs: https://partners.cbgc.io/docs/guide.md#3-authentication\nenvironments:\n- name: test\n  base_url: https://dev.partners.cbgc.io\n  key_prefix: pk_test_\n- name: production\n  base_url: https://partners.cbgc.io\n  key_prefix: pk_live_\nnotes:\n- A test key works only on https://dev.partners.cbgc.io and a live key only on https://partners.cbgc.io.\n- 'Rotation without downtime:\
  \ more than one active key can be held; ask Datasource for a new key, deploy it, then\n  ask them to revoke the old one. GET /status answers 200 for any working key.'\n- '401 invalid_api_key: the key is missing, invalid, revoked, or for the other environment.'\n- Sandbox keys are self-serve at https://join.cbgc.io/sandbox/ (changelog 2026-11-14); production keys come from\n  Datasource.\n- 'Webhooks are signed: X-Partner-Signature is the lowercase hex HMAC-SHA256 of the raw request body with the webhook\n  secret.'\n"
source_yaml_url: https://artifacts.apis.io/cbgc-io/authentication/cbgc-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Background Checks
- Screening
- Churches
- Ministry
- Volunteer Management
- Compliance
- Webhooks
- MCP
---
