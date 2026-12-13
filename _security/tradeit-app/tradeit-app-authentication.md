---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tradeit-app-brokerageconnection-api-openapi.yml
  format: yaml
  label: Trade It Brokerage Connection API
  slug: tradeit-app-brokerageconnection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeit-app/openapi/tradeit-app-brokerageconnection-api-openapi.yml
- filename: tradeit-app-partner-api-openapi.yml
  format: yaml
  label: Trade It Partner API
  slug: tradeit-app-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeit-app/openapi/tradeit-app-partner-api-openapi.yml
- filename: tradeit-app-tool-api-openapi.yml
  format: yaml
  label: Trade It Tool API
  slug: tradeit-app-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeit-app/openapi/tradeit-app-tool-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Trade It Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trade It declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Trade It
provider_slug: tradeit-app
scheme_count: 1
schemes:
- authorize_url: https://auth.tradeit.app/auth/v1/authorize
  evidence: 'Send either a Trade It API key or an OAuth access token as a bearer token for account, trading, and connection requests:'
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: Create an API key from the API keys page or obtain an OAuth access token via the OAuth 2.0 flow.
  location: header
  name: Bearer
  scopes:
  - asset:read
  - brokerage:read
  - brokerage:write
  - trade:read
  - trade:write
  - tool:execute
  - user:read
  type: http-bearer
slug: tradeit-app-authentication
source_filename: tradeit-app-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.tradeit.app/mcp#authentication
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.tradeit.app/mcp#authentication\nsources:\n- https://docs.tradeit.app/mcp#authentication\n- https://docs.tradeit.app/api#authentication\n- https://tradeit.app/account/api-keys\n- https://tradeit.app/.well-known/oauth-authorization-server\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send either a Trade It API key or an OAuth access token as a bearer token for account, trading, and connection requests:'\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  authorize_url: https://auth.tradeit.app/auth/v1/authorize\n  scopes:\n  - asset:read\n  - brokerage:read\n  - brokerage:write\n  - trade:read\n  - trade:write\n  - tool:execute\n  - user:read\n  how_to_obtain: Create an API key from the API keys page or obtain an OAuth access token via the OAuth 2.0 flow.\ndocs: https://docs.tradeit.app/mcp#authentication\n"
source_yaml_url: https://artifacts.apis.io/tradeit-app/authentication/tradeit-app-authentication.yml
summary_line: 1 scheme
tags:
- Brokerage API
- Trading SDK
- AI Integration
- Embedded trading
- Discord Bot
- ChatGPT integration
- iOS App
---
