---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stalkchain-com-account-status-api-openapi.yml
  format: yaml
  label: StalkChain Account & status API
  slug: stalkchain-com-account-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-account-status-api-openapi.yml
- filename: stalkchain-com-agent-wallet-api-openapi.yml
  format: yaml
  label: StalkChain Agent wallet API
  slug: stalkchain-com-agent-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-agent-wallet-api-openapi.yml
- filename: stalkchain-com-alerts-api-openapi.yml
  format: yaml
  label: StalkChain Alerts API
  slug: stalkchain-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-alerts-api-openapi.yml
- filename: stalkchain-com-catalog-api-openapi.yml
  format: yaml
  label: StalkChain Catalog API
  slug: stalkchain-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-catalog-api-openapi.yml
- filename: stalkchain-com-cross-chain-api-openapi.yml
  format: yaml
  label: StalkChain Cross Chain API
  slug: stalkchain-com-cross-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-cross-chain-api-openapi.yml
- filename: stalkchain-com-defi-api-openapi.yml
  format: yaml
  label: StalkChain De Fi API
  slug: stalkchain-com-defi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-defi-api-openapi.yml
- filename: stalkchain-com-leaderboards-boards-api-openapi.yml
  format: yaml
  label: StalkChain Leaderboards & boards API
  slug: stalkchain-com-leaderboards-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-leaderboards-boards-api-openapi.yml
- filename: stalkchain-com-live-activity-api-openapi.yml
  format: yaml
  label: StalkChain Live activity API
  slug: stalkchain-com-live-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-live-activity-api-openapi.yml
- filename: stalkchain-com-me-api-openapi.yml
  format: yaml
  label: StalkChain Me API
  slug: stalkchain-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-me-api-openapi.yml
- filename: stalkchain-com-perps-api-openapi.yml
  format: yaml
  label: StalkChain Perps API
  slug: stalkchain-com-perps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-perps-api-openapi.yml
- filename: stalkchain-com-quote-api-openapi.yml
  format: yaml
  label: StalkChain Quote API
  slug: stalkchain-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-quote-api-openapi.yml
- filename: stalkchain-com-solana-on-chain-api-openapi.yml
  format: yaml
  label: StalkChain Solana on-chain API
  slug: stalkchain-com-solana-on-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-solana-on-chain-api-openapi.yml
- filename: stalkchain-com-stonkfun-launchpad-api-openapi.yml
  format: yaml
  label: StalkChain StonkFun launchpad API
  slug: stalkchain-com-stonkfun-launchpad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-stonkfun-launchpad-api-openapi.yml
- filename: stalkchain-com-theses-api-openapi.yml
  format: yaml
  label: StalkChain Theses API
  slug: stalkchain-com-theses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-theses-api-openapi.yml
- filename: stalkchain-com-tokens-api-openapi.yml
  format: yaml
  label: StalkChain Tokens API
  slug: stalkchain-com-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-tokens-api-openapi.yml
- filename: stalkchain-com-tools-api-openapi.yml
  format: yaml
  label: StalkChain Tools API
  slug: stalkchain-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-tools-api-openapi.yml
- filename: stalkchain-com-traders-api-openapi.yml
  format: yaml
  label: StalkChain Traders API
  slug: stalkchain-com-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-traders-api-openapi.yml
- filename: stalkchain-com-trades-api-openapi.yml
  format: yaml
  label: StalkChain Trades API
  slug: stalkchain-com-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-trades-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: StalkChain Authentication
name_suffix: Authentication
oauth_flows: []
overview: StalkChain secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: StalkChain
provider_slug: stalkchain-com
scheme_count: 3
schemes:
- description: API key from the dashboard (sc_...) or an OAuth access token.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/stalkchain-com-openapi.yml
  type: http
- authorization_url: https://data.stalkchain.com/oauth/authorize
  description: OAuth 2.1 with dynamic client registration; a person approves the client in a browser. Access tokens last 1 hour, rotating refresh tokens 30 days.
  flow: authorizationCode
  name: oauth
  pkce: S256
  registration_url: https://data.stalkchain.com/oauth/register
  revocation_url: https://data.stalkchain.com/oauth/revoke
  scopes:
  - mcp
  token_url: https://data.stalkchain.com/oauth/token
  type: oauth2
- description: 'No account or key on /api/x402/tools/{name}: an unpaid POST answers 402 with a PAYMENT-REQUIRED header; repeat with PAYMENT-SIGNATURE. USDC on Base or Solana.'
  docs: https://data.stalkchain.com/llms.txt
  name: x402
  type: payment
slug: stalkchain-com-authentication
source_filename: stalkchain-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://data.stalkchain.com/api/v1/openapi.json\n- https://data.stalkchain.com/auth.md\n- https://data.stalkchain.com/.well-known/oauth-authorization-server\n- https://stalkchain.com/docs/guides/security\ndocs: https://data.stalkchain.com/auth.md\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key from the dashboard (sc_...) or an OAuth access token.\n  sources:\n  - openapi/stalkchain-com-openapi.yml\n- name: oauth\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_url: https://data.stalkchain.com/oauth/authorize\n  token_url: https://data.stalkchain.com/oauth/token\n  registration_url: https://data.stalkchain.com/oauth/register\n  revocation_url: https://data.stalkchain.com/oauth/revoke\n  scopes:\n  - mcp\n  description: OAuth 2.1 with dynamic client registration; a person approves the client in a browser. Access tokens\n\
  \    last 1 hour, rotating refresh tokens 30 days.\n- name: x402\n  type: payment\n  description: 'No account or key on /api/x402/tools/{name}: an unpaid POST answers 402 with a PAYMENT-REQUIRED\n    header; repeat with PAYMENT-SIGNATURE. USDC on Base or Solana.'\n  docs: https://data.stalkchain.com/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/stalkchain-com/authentication/stalkchain-com-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- Cryptocurrency
- Data
- Artificial Intelligence
- Blockchain
- Analytics
---
