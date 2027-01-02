---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nyria-io-alerts-api-openapi.yml
  format: yaml
  label: Nyria Alerts API
  slug: nyria-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyria-io/openapi/nyria-io-alerts-api-openapi.yml
- filename: nyria-io-orders-api-openapi.yml
  format: yaml
  label: Nyria Orders API
  slug: nyria-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyria-io/openapi/nyria-io-orders-api-openapi.yml
- filename: nyria-io-positions-api-openapi.yml
  format: yaml
  label: Nyria Positions API
  slug: nyria-io-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyria-io/openapi/nyria-io-positions-api-openapi.yml
- filename: nyria-io-webhook-api-openapi.yml
  format: yaml
  label: Nyria Webhook API
  slug: nyria-io-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyria-io/openapi/nyria-io-webhook-api-openapi.yml
auth_types: []
description: Nyria's REST API and MCP server take one strategy token as a bearer credential. The alert webhook carries the same token in its URL path.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Nyria Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nyria declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Nyria
provider_slug: nyria-io
scheme_count: 2
schemes:
- applies_to:
  - https://api.nyria.io/v1
  - https://api.nyria.io/mcp
  evidence: The API takes the token only in this header, never in the URL.
  format: 'Authorization: Bearer YOUR_STRATEGY_TOKEN'
  header: Authorization
  how_to_obtain: The token is the 64-character string at the end of the strategy's webhook URL. Copy it from the strategy's Integration tab.
  name: bearerAuth
  scheme: bearer
  type: http
- applies_to:
  - https://trades.nyria.io/webhooks/{token}
  evidence: The token in the path is the endpoint's only authentication. There is no signature header and no IP allowlist.
  in: path
  name: webhookToken
  type: path-token
slug: nyria-io-authentication
source_filename: nyria-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.nyria.io/rest-api
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.nyria.io/rest-api\nsources:\n- https://docs.nyria.io/rest-api\n- https://docs.nyria.io/alerts/mcp\n- https://docs.nyria.io/webhook-reference\n- https://docs.nyria.io/security\n- openapi/nyria-io-openapi.yml\ndescription: Nyria's REST API and MCP server take one strategy token as a bearer credential. The alert webhook carries the same token in its URL\n  path.\nschemes:\n- type: http\n  scheme: bearer\n  name: bearerAuth\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_STRATEGY_TOKEN'\n  applies_to:\n  - https://api.nyria.io/v1\n  - https://api.nyria.io/mcp\n  how_to_obtain: The token is the 64-character string at the end of the strategy's webhook URL. Copy it from the strategy's Integration tab.\n  evidence: The API takes the token only in this header, never in the URL.\n- type: path-token\n  name: webhookToken\n  in: path\n  applies_to:\n  - https://trades.nyria.io/webhooks/{token}\n  evidence:\
  \ The token in the path is the endpoint's only authentication. There is no signature header and no IP allowlist.\ntoken_scope: One token per strategy. It sends to that strategy and reads it and your own accounts with a bot on it.\nrotation:\n  how: Rotate token on the Integration tab; the old webhook URL, REST and MCP access stop at once.\n  docs: https://docs.nyria.io/alerts/rotate-webhook-url\nbroker_connections:\n  note: How a user connects a brokerage account to Nyria. These are not credentials for the Nyria API.\n  connections:\n  - broker: Charles Schwab\n    method: oauth sign-in\n    evidence: You sign in to Schwab as usual and grant Nyria access on Schwab's own authorization screen.\n    source: https://nyria.io/guides/schwab-automated-trading-alerts\n  - broker: Kraken\n    method: API key\n    evidence: Copy the API key and the private key.\n    source: https://nyria.io/guides/nyria-kraken-api-key-permissions\n  - broker: My Funded Perps\n    method: API key\n    evidence: Create\
  \ a Read And Trade key in My Funded Perps, Live or Test.\n    source: https://nyria.io/guides/nyria-my-funded-perps-api-key\n  - broker: Binance.US\n    method: API key\n    evidence: Create a system-generated key in Binance.US API Management. Keep Read on, turn on Spot Trading and leave Withdrawals off.\n    source: https://nyria.io/guides/nyria-binance-us-api-key\ndocs: https://docs.nyria.io/rest-api#authentication\n"
source_yaml_url: https://artifacts.apis.io/nyria-io/authentication/nyria-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Trading
- Automation
- Alerts
- Brokerage
---
