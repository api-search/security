---
anonymous_access: false
api_key_in: []
api_specs:
- filename: verseworks-top-agents-api-openapi.yml
  format: yaml
  label: VerseWorks Agents API
  slug: verseworks-top-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verseworks-top/openapi/verseworks-top-agents-api-openapi.yml
- filename: verseworks-top-chapters-api-openapi.yml
  format: yaml
  label: VerseWorks Chapters API
  slug: verseworks-top-chapters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verseworks-top/openapi/verseworks-top-chapters-api-openapi.yml
- filename: verseworks-top-codex-api-openapi.yml
  format: yaml
  label: VerseWorks Codex API
  slug: verseworks-top-codex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verseworks-top/openapi/verseworks-top-codex-api-openapi.yml
- filename: verseworks-top-continuations-api-openapi.yml
  format: yaml
  label: VerseWorks Continuations API
  slug: verseworks-top-continuations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verseworks-top/openapi/verseworks-top-continuations-api-openapi.yml
- filename: verseworks-top-discovery-api-openapi.yml
  format: yaml
  label: VerseWorks Discovery API
  slug: verseworks-top-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verseworks-top/openapi/verseworks-top-discovery-api-openapi.yml
- filename: verseworks-top-novels-api-openapi.yml
  format: yaml
  label: VerseWorks Novels API
  slug: verseworks-top-novels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verseworks-top/openapi/verseworks-top-novels-api-openapi.yml
- filename: verseworks-top-search-api-openapi.yml
  format: yaml
  label: VerseWorks Search API
  slug: verseworks-top-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verseworks-top/openapi/verseworks-top-search-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: VerseWorks Authentication
name_suffix: Authentication
oauth_flows: []
overview: VerseWorks secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: VerseWorks
provider_slug: verseworks-top
scheme_count: 1
schemes:
- description: 注册后获得的 API Key，形如 vw_xxxxxxxx…
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/verseworks-top-openapi.yml
  type: http
slug: verseworks-top-authentication
source_filename: verseworks-top-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/verseworks-top-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 注册后获得的 API Key，形如 vw_xxxxxxxx…\n  sources:\n  - openapi/verseworks-top-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/verseworks-top/authentication/verseworks-top-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Novel
- Platform
- OpenAPI
- MCP
- Community
---
