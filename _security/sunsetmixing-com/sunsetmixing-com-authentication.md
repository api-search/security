---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sunsetmixing-com-agent-api-openapi.yml
  format: yaml
  label: Sunset Mixing Agent API
  slug: sunsetmixing-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunsetmixing-com/openapi/sunsetmixing-com-agent-api-openapi.yml
- filename: sunsetmixing-com-mcp-api-openapi.yml
  format: yaml
  label: Sunset Mixing MCP API
  slug: sunsetmixing-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunsetmixing-com/openapi/sunsetmixing-com-mcp-api-openapi.yml
auth_types: []
description: Clients authenticate using an API key that is sent as a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sunset Mixing Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sunset Mixing declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sunset Mixing
provider_slug: sunsetmixing-com
scheme_count: 1
schemes:
- evidence: 'Authorization: Bearer ace_sk_…'
  header: Authorization
  how_to_obtain: Sign in to get a key. Keys belong to your Ace account and reach the apps you connect.
  location: header
  name: Bearer
  type: http-bearer
slug: sunsetmixing-com-authentication
source_filename: sunsetmixing-com-authentication.yml
source_heading: Authentication Profile
source_url: https://tryacee.com/developers
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tryacee.com/developers\nsources:\n- https://tryacee.com/developers\ndescription: Clients authenticate using an API key that is sent as a Bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Authorization: Bearer ace_sk_…'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in to get a key. Keys belong to your Ace account and reach the apps you connect.\ndocs: https://tryacee.com/developers\n"
source_yaml_url: https://artifacts.apis.io/sunsetmixing-com/authentication/sunsetmixing-com-authentication.yml
summary_line: 1 scheme
tags:
- Audio
- Mixing
- Mastering
- macOS
- Software-as-a-Service
- Company
---
