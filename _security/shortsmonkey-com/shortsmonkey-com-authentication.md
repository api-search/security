---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shortsmonkey-com-auth-api-openapi.yml
  format: yaml
  label: ShortsMonkey Auth API
  slug: shortsmonkey-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsmonkey-com/openapi/shortsmonkey-com-auth-api-openapi.yml
- filename: shortsmonkey-com-credits-api-openapi.yml
  format: yaml
  label: ShortsMonkey Credits API
  slug: shortsmonkey-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsmonkey-com/openapi/shortsmonkey-com-credits-api-openapi.yml
- filename: shortsmonkey-com-rankings-api-openapi.yml
  format: yaml
  label: ShortsMonkey Rankings API
  slug: shortsmonkey-com-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsmonkey-com/openapi/shortsmonkey-com-rankings-api-openapi.yml
- filename: shortsmonkey-com-videos-api-openapi.yml
  format: yaml
  label: ShortsMonkey Videos API
  slug: shortsmonkey-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsmonkey-com/openapi/shortsmonkey-com-videos-api-openapi.yml
auth_types: []
description: Authentication schemes for ShortsMonkey API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ShortsMonkey Authentication
name_suffix: Authentication
oauth_flows: []
overview: ShortsMonkey declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ShortsMonkey
provider_slug: shortsmonkey-com
scheme_count: 1
schemes:
- evidence: Every request uses a Bearer token. API keys are accepted only in the Authorization header.
  header: Authorization
  location: header
  name: Bearer
  scopes:
  - api:read
  - mcp:read
  type: http-bearer
slug: shortsmonkey-com-authentication
source_filename: shortsmonkey-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.shortsmonkey.com/en/docs/authentication
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.shortsmonkey.com/en/docs/authentication\nsources:\n- https://www.shortsmonkey.com/en/docs/authentication\ndescription: Authentication schemes for ShortsMonkey API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Every request uses a Bearer token. API keys are accepted only in the Authorization header.\n  location: header\n  header: Authorization\n  scopes:\n  - api:read\n  - mcp:read\ndocs: https://www.shortsmonkey.com/en/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/shortsmonkey-com/authentication/shortsmonkey-com-authentication.yml
summary_line: 1 scheme
tags:
- Video Analytics
- YouTube
- Shorts
- Marketing
- Content Creation
---
