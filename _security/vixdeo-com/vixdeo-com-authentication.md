---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vixdeo-com-channels-api-openapi.yml
  format: yaml
  label: Vixdeo Channels API
  slug: vixdeo-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vixdeo-com/openapi/vixdeo-com-channels-api-openapi.yml
- filename: vixdeo-com-mcp-api-openapi.yml
  format: yaml
  label: Vixdeo MCP API
  slug: vixdeo-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vixdeo-com/openapi/vixdeo-com-mcp-api-openapi.yml
- filename: vixdeo-com-productions-api-openapi.yml
  format: yaml
  label: Vixdeo Productions API
  slug: vixdeo-com-productions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vixdeo-com/openapi/vixdeo-com-productions-api-openapi.yml
- filename: vixdeo-com-usage-api-openapi.yml
  format: yaml
  label: Vixdeo Usage API
  slug: vixdeo-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vixdeo-com/openapi/vixdeo-com-usage-api-openapi.yml
- filename: vixdeo-com-webhooks-api-openapi.yml
  format: yaml
  label: Vixdeo Webhooks API
  slug: vixdeo-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vixdeo-com/openapi/vixdeo-com-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Vixdeo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vixdeo secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Vixdeo
provider_slug: vixdeo-com
scheme_count: 1
schemes:
- name: VbpApiKey
  scheme: bearer
  sources:
  - openapi/vixdeo-com-openapi.json
  type: http
slug: vixdeo-com-authentication
source_filename: vixdeo-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/vixdeo-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: VbpApiKey\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/vixdeo-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/vixdeo-com/authentication/vixdeo-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Video
- Editorial
- Platform
---
