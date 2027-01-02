---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: keygarden-io-mcp-api-openapi.yml
  format: yaml
  label: KeyGarden MCP API
  slug: keygarden-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-mcp-api-openapi.yml
- filename: keygarden-io-packs-api-openapi.yml
  format: yaml
  label: KeyGarden Packs API
  slug: keygarden-io-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-packs-api-openapi.yml
- filename: keygarden-io-public-api-openapi.yml
  format: yaml
  label: KeyGarden Public API
  slug: keygarden-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-public-api-openapi.yml
- filename: keygarden-io-push-api-openapi.yml
  format: yaml
  label: KeyGarden Push API
  slug: keygarden-io-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-push-api-openapi.yml
- filename: keygarden-io-qr-push-api-openapi.yml
  format: yaml
  label: KeyGarden Qr Push API
  slug: keygarden-io-qr-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-qr-push-api-openapi.yml
- filename: keygarden-io-stamp-api-openapi.yml
  format: yaml
  label: KeyGarden Stamp API
  slug: keygarden-io-stamp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-stamp-api-openapi.yml
- filename: keygarden-io-usage-api-openapi.yml
  format: yaml
  label: KeyGarden Usage API
  slug: keygarden-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-usage-api-openapi.yml
- filename: keygarden-io-verify-api-openapi.yml
  format: yaml
  label: KeyGarden Verify API
  slug: keygarden-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-verify-api-openapi.yml
- filename: keygarden-io-well-known-api-openapi.yml
  format: yaml
  label: KeyGarden .well Known API
  slug: keygarden-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-well-known-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: KeyGarden Authentication
name_suffix: Authentication
oauth_flows: []
overview: KeyGarden secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: KeyGarden
provider_slug: keygarden-io
scheme_count: 3
schemes:
- description: The same prepaid pack key (wp_...), sent in its own header.
  in: header
  name: packKeyHeader
  parameter: X-Pack-Key
  sources:
  - openapi/keygarden-io-openapi.yml
  type: apiKey
- description: 'Prepaid transfer key (wt_...) returned once by a paid transfer start. May also be sent as Authorization: Bearer wt_...'
  in: header
  name: transferKey
  parameter: X-Transfer-Key
  sources:
  - openapi/keygarden-io-openapi.yml
  type: apiKey
- description: Prepaid pack key (wp_...) returned once by a paid pack purchase. Each stamp deducts one. May also be sent as X-Pack-Key when the Authorization header carries an MPP payment credential.
  name: packKey
  scheme: bearer
  sources:
  - openapi/keygarden-io-openapi.yml
  type: http
slug: keygarden-io-authentication
source_filename: keygarden-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: derived\nsource: openapi/keygarden-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: packKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-Pack-Key\n  description: The same prepaid pack key (wp_...), sent in its own header.\n  sources:\n  - openapi/keygarden-io-openapi.yml\n- name: transferKey\n  type: apiKey\n  in: header\n  parameter: X-Transfer-Key\n  description: 'Prepaid transfer key (wt_...) returned once by a paid transfer start. May also\n    be sent as Authorization: Bearer wt_...'\n  sources:\n  - openapi/keygarden-io-openapi.yml\n- name: packKey\n  type: http\n  scheme: bearer\n  description: Prepaid pack key (wp_...) returned once by a paid pack purchase. Each stamp deducts\n    one. May also be sent as X-Pack-Key when the Authorization header carries an MPP payment\n    credential.\n  sources:\n  - openapi/keygarden-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/keygarden-io/authentication/keygarden-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Proof-of-Record
- Stamping
- Supply-Chain
- API
---
