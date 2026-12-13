---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ssemble-com-openapi-generated.yml
  format: yaml
  label: Ssemble API
  slug: ssemble-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssemble-com/openapi/_ae-authored/ssemble-com-openapi-generated.yml
auth_types: []
description: Authentication schemes for Ssemble API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Ssemble Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ssemble declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Ssemble
provider_slug: ssemble-com
scheme_count: 3
schemes:
- evidence: 'Send it in the X-Ssemble-API-Key header: X-Ssemble-API-Key: YOUR_API_KEY'
  header: X-Ssemble-API-Key
  how_to_obtain: Generate API keys from the Ssemble dashboard (profile icon → API Keys).
  location: header
  name: X-Ssemble-API-Key
  type: apiKey
- evidence: 'Include your API key in every request header using either format: X-API-Key header (recommended)'
  header: X-API-Key
  how_to_obtain: Generate API keys from the Ssemble dashboard (profile icon → API Keys).
  location: header
  name: X-API-Key
  type: apiKey
- evidence: Authorization Bearer header
  header: Authorization
  how_to_obtain: Generate API keys from the Ssemble dashboard (profile icon → API Keys).
  location: header
  name: Authorization Bearer
  type: apiKey
slug: ssemble-com-authentication
source_filename: ssemble-com-authentication.yml
source_heading: Authentication Profile
source_url: https://help.ssemble.com/docs/developers/mcp-server-authentication
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.ssemble.com/docs/developers/mcp-server-authentication\nsources:\n- https://help.ssemble.com/docs/developers/mcp-server-authentication\n- https://www.ssemble.com/docs/authentication\n- https://help.ssemble.com/docs/getting-started/game-mode-split-screen-clips-for-gaming-streams\n- https://help.ssemble.com/docs/getting-started/what-is-ssemble-shorts-maker-and-how-does-it-work\ndescription: Authentication schemes for Ssemble API\nschemes:\n- type: apiKey\n  name: X-Ssemble-API-Key\n  evidence: 'Send it in the X-Ssemble-API-Key header: X-Ssemble-API-Key: YOUR_API_KEY'\n  location: header\n  header: X-Ssemble-API-Key\n  how_to_obtain: Generate API keys from the Ssemble dashboard (profile icon → API Keys).\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Include your API key in every request header using either format: X-API-Key header (recommended)'\n  location: header\n\
  \  header: X-API-Key\n  how_to_obtain: Generate API keys from the Ssemble dashboard (profile icon → API Keys).\n- type: apiKey\n  name: Authorization Bearer\n  evidence: Authorization Bearer header\n  location: header\n  header: Authorization\n  how_to_obtain: Generate API keys from the Ssemble dashboard (profile icon → API Keys).\nnote: No OAuth2, http-basic, or other authentication types are documented.\ndocs: https://help.ssemble.com/docs/developers/mcp-server-authentication\n"
source_yaml_url: https://artifacts.apis.io/ssemble-com/authentication/ssemble-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Video
- Clip Maker
- Short-form
---
