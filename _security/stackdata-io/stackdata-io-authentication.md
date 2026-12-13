---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: stackdata-io-account-api-openapi.yml
  format: yaml
  label: StackData Account API
  slug: stackdata-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-account-api-openapi.yml
- filename: stackdata-io-auth-api-openapi.yml
  format: yaml
  label: StackData Auth API
  slug: stackdata-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-auth-api-openapi.yml
- filename: stackdata-io-boards-api-openapi.yml
  format: yaml
  label: StackData Boards API
  slug: stackdata-io-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-boards-api-openapi.yml
- filename: stackdata-io-discovery-api-openapi.yml
  format: yaml
  label: StackData Discovery API
  slug: stackdata-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-discovery-api-openapi.yml
- filename: stackdata-io-export-api-openapi.yml
  format: yaml
  label: StackData Export API
  slug: stackdata-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-export-api-openapi.yml
- filename: stackdata-io-mcp-api-openapi.yml
  format: yaml
  label: StackData MCP API
  slug: stackdata-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-mcp-api-openapi.yml
- filename: stackdata-io-resolution-api-openapi.yml
  format: yaml
  label: StackData Resolution API
  slug: stackdata-io-resolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-resolution-api-openapi.yml
- filename: stackdata-io-stored-tables-api-openapi.yml
  format: yaml
  label: StackData Stored tables API
  slug: stackdata-io-stored-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-stored-tables-api-openapi.yml
- filename: stackdata-io-system-api-openapi.yml
  format: yaml
  label: StackData System API
  slug: stackdata-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-system-api-openapi.yml
- filename: stackdata-io-tariffs-api-openapi.yml
  format: yaml
  label: StackData Tariffs API
  slug: stackdata-io-tariffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-tariffs-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: StackData Authentication
name_suffix: Authentication
oauth_flows: []
overview: StackData secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: StackData
provider_slug: stackdata-io
scheme_count: 3
schemes:
- description: Your StackData API key. Optional — omit it to use the free tier (identified by IP).
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/stackdata-io-openapi.json
  type: apiKey
- description: The httpOnly session cookie set at sign-in (production, same-site).
  in: cookie
  name: SessionCookie
  parameter: sd_session
  sources:
  - openapi/stackdata-io-openapi.json
  type: apiKey
- description: 'The session token returned in the login body, sent as `Authorization: Bearer <token>` (the app''s cross-origin path).'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/stackdata-io-openapi.json
  type: http
slug: stackdata-io-authentication
source_filename: stackdata-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/stackdata-io-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Your StackData API key. Optional — omit it to use the free tier (identified by\n    IP).\n  sources:\n  - openapi/stackdata-io-openapi.json\n- name: SessionCookie\n  type: apiKey\n  in: cookie\n  parameter: sd_session\n  description: The httpOnly session cookie set at sign-in (production, same-site).\n  sources:\n  - openapi/stackdata-io-openapi.json\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'The session token returned in the login body, sent as `Authorization: Bearer\n    <token>` (the app''s cross-origin path).'\n  sources:\n  - openapi/stackdata-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/stackdata-io/authentication/stackdata-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Data
- Public Data
- Government
- Platform
---
