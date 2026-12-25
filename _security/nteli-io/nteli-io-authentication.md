---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nteli-io-aftermarket-api-openapi.yml
  format: yaml
  label: Nteli Aftermarket API
  slug: nteli-io-aftermarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-aftermarket-api-openapi.yml
- filename: nteli-io-channel-api-openapi.yml
  format: yaml
  label: Nteli Channel API
  slug: nteli-io-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-channel-api-openapi.yml
- filename: nteli-io-configurations-api-openapi.yml
  format: yaml
  label: Nteli Configurations API
  slug: nteli-io-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-configurations-api-openapi.yml
- filename: nteli-io-deal-desk-api-openapi.yml
  format: yaml
  label: Nteli Deal Desk API
  slug: nteli-io-deal-desk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-deal-desk-api-openapi.yml
- filename: nteli-io-eco-api-openapi.yml
  format: yaml
  label: Nteli Eco API
  slug: nteli-io-eco-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-eco-api-openapi.yml
- filename: nteli-io-events-api-openapi.yml
  format: yaml
  label: Nteli Events API
  slug: nteli-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-events-api-openapi.yml
- filename: nteli-io-governance-api-openapi.yml
  format: yaml
  label: Nteli Governance API
  slug: nteli-io-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-governance-api-openapi.yml
- filename: nteli-io-insights-api-openapi.yml
  format: yaml
  label: Nteli Insights API
  slug: nteli-io-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-insights-api-openapi.yml
- filename: nteli-io-ledger-api-openapi.yml
  format: yaml
  label: Nteli Ledger API
  slug: nteli-io-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-ledger-api-openapi.yml
- filename: nteli-io-me-api-openapi.yml
  format: yaml
  label: Nteli Me API
  slug: nteli-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-me-api-openapi.yml
- filename: nteli-io-models-api-openapi.yml
  format: yaml
  label: Nteli Models API
  slug: nteli-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-models-api-openapi.yml
- filename: nteli-io-negotiations-api-openapi.yml
  format: yaml
  label: Nteli Negotiations API
  slug: nteli-io-negotiations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-negotiations-api-openapi.yml
- filename: nteli-io-order-packets-api-openapi.yml
  format: yaml
  label: Nteli Order Packets API
  slug: nteli-io-order-packets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-order-packets-api-openapi.yml
- filename: nteli-io-price-book-api-openapi.yml
  format: yaml
  label: Nteli Price Book API
  slug: nteli-io-price-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-price-book-api-openapi.yml
- filename: nteli-io-price-governance-add-on-api-openapi.yml
  format: yaml
  label: Nteli Price governance (add-on) API
  slug: nteli-io-price-governance-add-on-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-price-governance-add-on-api-openapi.yml
- filename: nteli-io-quotes-api-openapi.yml
  format: yaml
  label: Nteli Quotes API
  slug: nteli-io-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-quotes-api-openapi.yml
- filename: nteli-io-rebates-commissions-api-openapi.yml
  format: yaml
  label: Nteli Rebates Commissions API
  slug: nteli-io-rebates-commissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-rebates-commissions-api-openapi.yml
- filename: nteli-io-rule-watch-api-openapi.yml
  format: yaml
  label: Nteli Rule watch API
  slug: nteli-io-rule-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-rule-watch-api-openapi.yml
- filename: nteli-io-add-ons-api-openapi.yml
  format: yaml
  label: Nteli Add Ons API
  slug: nteli-io-add-ons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-add-ons-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nteli Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Nteli secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Nteli
provider_slug: nteli-io
scheme_count: 1
schemes:
- flows:
  - flow: clientCredentials
    scopes: 22
    tokenUrl: https://quote.nteli.io/api/v1/oauth/token
  name: clientCredentials
  sources:
  - openapi/nteli-io-openapi.yml
  type: oauth2
slug: nteli-io-authentication
source_filename: nteli-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://quote.nteli.io/docs\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: clientCredentials\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://quote.nteli.io/api/v1/oauth/token\n    scopes: 22\n  sources:\n  - openapi/nteli-io-openapi.yml\ndocs: https://quote.nteli.io/docs\nderived_from: openapi/nteli-io-openapi.yml\nmcp_connector_auth:\n  endpoint: https://quote.nteli.io/mcp\n  description: 'Docs: \"Sign in with your email: we send a one-time code (type it in\n    the same window) and a link.\" Codes and links \"work once and expire after 30 minutes.\"\n    The engine docs add \"Connection instructions (OAuth) ship with self-serve launch.\"'\n  evidence:\n  - https://quote.nteli.io/docs\n  - https://nteli.io/docs\nnote: REST API auth is OAuth 2.0 client credentials per the OpenAPI (token URL https://quote.nteli.io/api/v1/oauth/token);\n  the token endpoint\
  \ was read from the contract and not called. The public docs pages\n  do not document REST API credential issuance.\n"
source_yaml_url: https://artifacts.apis.io/nteli-io/authentication/nteli-io-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- CPQ
- Quoting
- Manufacturing
- Quote-to-Cash
- Salesforce
- MCP
- Pricing
- Channel Revenue Management
---
