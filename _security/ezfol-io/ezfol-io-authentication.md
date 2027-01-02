---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: ezfol-io-analysis-api-openapi.yml
  format: yaml
  label: EZFol.io Analysis API
  slug: ezfol-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-analysis-api-openapi.yml
- filename: ezfol-io-chart-api-openapi.yml
  format: yaml
  label: EZFol.io Chart API
  slug: ezfol-io-chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-chart-api-openapi.yml
- filename: ezfol-io-crypto-api-openapi.yml
  format: yaml
  label: EZFol.io Crypto API
  slug: ezfol-io-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-crypto-api-openapi.yml
- filename: ezfol-io-markets-api-openapi.yml
  format: yaml
  label: EZFol.io Markets API
  slug: ezfol-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-markets-api-openapi.yml
- filename: ezfol-io-portfolio-api-openapi.yml
  format: yaml
  label: EZFol.io Portfolio API
  slug: ezfol-io-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-portfolio-api-openapi.yml
- filename: ezfol-io-query-api-openapi.yml
  format: yaml
  label: EZFol.io Query API
  slug: ezfol-io-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-query-api-openapi.yml
- filename: ezfol-io-stock-api-openapi.yml
  format: yaml
  label: EZFol.io Stock API
  slug: ezfol-io-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-stock-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: EZFol.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: EZFol.io secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: EZFol.io
provider_slug: ezfol-io
scheme_count: 2
schemes:
- applies_to: EZFol.io API (REST)
  description: Every request carries your API key in the x-api-key header. The key identifies your account; endpoints that act on portfolios only reach portfolios that account owns or advises. (OpenAPI info.description)
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/ezfol-io-openapi.yml
  type: apiKey
- applies_to: EZFol.io MCP Connector (https://api.ezfol.io/mcp)
  dynamic_client_registration: https://api.ezfol.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://api.ezfol.io/oauth/authorize
      scopes:
        portfolio:read: Read portfolios, clients, holdings, settings, alerts and reports
        portfolio:write: Create and change clients, portfolios, settings, alerts and reports
      tokenUrl: https://api.ezfol.io/oauth/token
  name: MCPOAuth
  pkce: S256
  revocation_endpoint: https://api.ezfol.io/oauth/revoke
  sources:
  - https://api.ezfol.io/.well-known/oauth-authorization-server
  - https://www.ezfol.io/docs/mcp/
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: ezfol-io-authentication
source_filename: ezfol-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.ezfol.io/docs/mcp/\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/ezfol-io-openapi.yml\n  applies_to: EZFol.io API (REST)\n  description: Every request carries your API key in the x-api-key header. The key identifies your account; endpoints that act on portfolios only reach portfolios that account owns or advises. (OpenAPI info.description)\n- name: MCPOAuth\n  type: oauth2\n  applies_to: EZFol.io MCP Connector (https://api.ezfol.io/mcp)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.ezfol.io/oauth/authorize\n      tokenUrl: https://api.ezfol.io/oauth/token\n      scopes:\n        portfolio:read: Read portfolios, clients, holdings, settings, alerts and reports\n        portfolio:write: Create and change clients, portfolios, settings, alerts and reports\n  pkce:\
  \ S256\n  dynamic_client_registration: https://api.ezfol.io/oauth/register\n  revocation_endpoint: https://api.ezfol.io/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  sources:\n  - https://api.ezfol.io/.well-known/oauth-authorization-server\n  - https://www.ezfol.io/docs/mcp/\ndocs: https://www.ezfol.io/docs/mcp/\nreference: https://ezfolio-enterprise-server.herokuapp.com/docs\n"
source_yaml_url: https://artifacts.apis.io/ezfol-io/authentication/ezfol-io-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- Financial Advisors
- Portfolio Management
- Wealth Management
- Investment Analytics
- Market Data
- MCP
- Reporting
---
