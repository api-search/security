---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: trendswap-app-account-credits-api-openapi.yml
  format: yaml
  label: TrendSwap Account & Credits API
  slug: trendswap-app-account-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-account-credits-api-openapi.yml
- filename: trendswap-app-media-portraits-api-openapi.yml
  format: yaml
  label: TrendSwap Media & Portraits API
  slug: trendswap-app-media-portraits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-media-portraits-api-openapi.yml
- filename: trendswap-app-model-context-protocol-mcp-api-openapi.yml
  format: yaml
  label: TrendSwap Model Context Protocol (MCP) API
  slug: trendswap-app-model-context-protocol-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-model-context-protocol-mcp-api-openapi.yml
- filename: trendswap-app-system-api-openapi.yml
  format: yaml
  label: TrendSwap System API
  slug: trendswap-app-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-system-api-openapi.yml
- filename: trendswap-app-templates-api-openapi.yml
  format: yaml
  label: TrendSwap Templates API
  slug: trendswap-app-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-templates-api-openapi.yml
- filename: trendswap-app-video-generation-api-openapi.yml
  format: yaml
  label: TrendSwap Video Generation API
  slug: trendswap-app-video-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-video-generation-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: TrendSwap Authentication
name_suffix: Authentication
oauth_flows: []
overview: TrendSwap secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: TrendSwap
provider_slug: trendswap-app
scheme_count: 2
schemes:
- bearerFormat: API Key
  description: 'TrendSwap API Key in format: Bearer sk_... (obtain from https://trendswap.app/settings/apikeys)'
  name: ApiKeyAuth
  scheme: bearer
  sources:
  - openapi/trendswap-app-openapi.json
  type: http
- description: TrendSwap API Key passed in the X-API-Key header
  in: header
  name: XApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/trendswap-app-openapi.json
  type: apiKey
slug: trendswap-app-authentication
source_filename: trendswap-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/trendswap-app-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: 'TrendSwap API Key in format: Bearer sk_... (obtain from https://trendswap.app/settings/apikeys)'\n  sources:\n  - openapi/trendswap-app-openapi.json\n- name: XApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: TrendSwap API Key passed in the X-API-Key header\n  sources:\n  - openapi/trendswap-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/trendswap-app/authentication/trendswap-app-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Artificial Intelligence
- Video
- Meme
- Templates
---
