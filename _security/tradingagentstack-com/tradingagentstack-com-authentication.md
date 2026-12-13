---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tradingagentstack-com-openapi-generated.yml
  format: yaml
  label: TradingAgentStack API
  slug: tradingagentstack-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingagentstack-com/openapi/_ae-authored/tradingagentstack-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TradingAgentStack Authentication
name_suffix: Authentication
oauth_flows: []
overview: TradingAgentStack declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TradingAgentStack
provider_slug: tradingagentstack-com
scheme_count: 1
schemes:
- evidence: 'It uses OAuth: your client opens moomoo''s consent page, you log in and choose scopes, and the client stores the token.'
  flows:
  - client_credentials
  header: Authorization
  how_to_obtain: User logs in via moomoo's OAuth consent page and grants the desired scopes; the client stores the access token.
  location: header
  name: moomoo OAuth
  scopes:
  - quote:read
  - quote:write
  - trade:read
  - trade:write
  type: oauth2
slug: tradingagentstack-com-authentication
source_filename: tradingagentstack-com-authentication.yml
source_heading: Authentication Profile
source_url: https://tradingagentstack.com/exchange-api-key-safety/
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tradingagentstack.com/exchange-api-key-safety/\nsources:\n- https://tradingagentstack.com/exchange-api-key-safety/\n- https://tradingagentstack.com/guides/connect-claude-to-moomoo-mcp/\n- https://tradingagentstack.com/guides/safe-exchange-api-key-3commas-bitsgap/\n- https://tradingagentstack.com/exchange-api-key-safety/binance/\nschemes:\n- type: oauth2\n  name: moomoo OAuth\n  evidence: 'It uses OAuth: your client opens moomoo''s consent page, you log in and choose scopes, and the client stores the token.'\n  location: header\n  header: Authorization\n  flows:\n  - client_credentials\n  scopes:\n  - quote:read\n  - quote:write\n  - trade:read\n  - trade:write\n  how_to_obtain: User logs in via moomoo's OAuth consent page and grants the desired scopes; the client stores the access token.\ndocs: https://tradingagentstack.com/exchange-api-key-safety/\n"
source_yaml_url: https://artifacts.apis.io/tradingagentstack-com/authentication/tradingagentstack-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Trading
- Bots
- Market Data
- Rankings
---
