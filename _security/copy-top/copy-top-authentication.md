---
anonymous_access: false
api_key_in: []
api_specs:
- filename: copy-top-account-api-openapi.yml
  format: yaml
  label: copy.top Account API
  slug: copy-top-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-account-api-openapi.yml
- filename: copy-top-agent-api-openapi.yml
  format: yaml
  label: copy.top Agent API
  slug: copy-top-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-agent-api-openapi.yml
- filename: copy-top-coins-api-openapi.yml
  format: yaml
  label: copy.top Coins API
  slug: copy-top-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-coins-api-openapi.yml
- filename: copy-top-feed-api-openapi.yml
  format: yaml
  label: copy.top Feed API
  slug: copy-top-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-feed-api-openapi.yml
- filename: copy-top-hyperliquid-api-openapi.yml
  format: yaml
  label: copy.top Hyperliquid API
  slug: copy-top-hyperliquid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-hyperliquid-api-openapi.yml
- filename: copy-top-signals-api-openapi.yml
  format: yaml
  label: copy.top Signals API
  slug: copy-top-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-signals-api-openapi.yml
- filename: copy-top-traders-api-openapi.yml
  format: yaml
  label: copy.top Traders API
  slug: copy-top-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-traders-api-openapi.yml
auth_types: []
description: Authentication for copy.top APIs
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: copy.top Authentication
name_suffix: Authentication
oauth_flows: []
overview: copy.top declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: copy.top
provider_slug: copy-top
scheme_count: 3
schemes:
- alternative_evidence: 'with a key, send it as Authorization: Bearer YOUR_KEY (or x-api-key).'
  alternative_header: x-api-key
  evidence: 'add the header Authorization: Bearer YOUR_KEY. a key raises the limits, adds the alert webhook tools and turns on paper trading (see paper trading).'
  header: Authorization
  how_to_obtain: POST https://copy.top/v1/keys (free, no account; key returned in the answer or by email), or create one at copy.top/account#api. Rotate with POST /v1/keys/rotate, revoke with DELETE /v1/keys.
  location: header
  name: Authorization
  type: http-bearer
- evidence: open without a key.
  how_to_obtain: No authentication required for public endpoints.
  name: none
  type: other
- endpoint: https://copy.top/mcp/account
  evidence: the address https://copy.top/mcp/account asks you to sign in to copy.top instead of sending a key.
  location: mcp
  name: MCP account sign-in
  note: Sign-in flow for MCP clients (custom connector, click allow); not declared as an OpenAPI securityScheme.
  source: https://copy.top/docs/paper-trading.md
  type: oauth2
slug: copy-top-authentication
source_filename: copy-top-authentication.yml
source_heading: Authentication Profile
source_url: https://copy.top/docs/tools/get-token.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://copy.top/docs/tools/get-token.md\nsources:\n- https://copy.top/docs/tools/get-token.md\n- https://copy.top/docs/tools/get-token\n- https://copy.top/docs/quickstart.md\n- https://copy.top/docs/mcp-setup.md\n- https://copy.top/docs/rest-api.md\n- https://copy.top/docs/keys-limits-pricing.md\n- https://copy.top/docs/paper-trading.md\ndescription: Authentication for copy.top APIs\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'add the header Authorization: Bearer YOUR_KEY. a key raises the limits, adds the alert webhook tools and turns on paper trading (see paper\n    trading).'\n  location: header\n  header: Authorization\n  how_to_obtain: POST https://copy.top/v1/keys (free, no account; key returned in the answer or by email), or create one at copy.top/account#api. Rotate\n    with POST /v1/keys/rotate, revoke with DELETE /v1/keys.\n  alternative_header:\
  \ x-api-key\n  alternative_evidence: 'with a key, send it as Authorization: Bearer YOUR_KEY (or x-api-key).'\n- type: other\n  name: none\n  evidence: open without a key.\n  how_to_obtain: No authentication required for public endpoints.\n- type: oauth2\n  name: MCP account sign-in\n  location: mcp\n  endpoint: https://copy.top/mcp/account\n  evidence: the address https://copy.top/mcp/account asks you to sign in to copy.top instead of sending a key.\n  note: Sign-in flow for MCP clients (custom connector, click allow); not declared as an OpenAPI securityScheme.\n  source: https://copy.top/docs/paper-trading.md\ndocs: https://copy.top/docs/tools/get-token.md\n"
source_yaml_url: https://artifacts.apis.io/copy-top/authentication/copy-top-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Cryptocurrency
- Copy Trading
- Trading Data
- Solana
- Hyperliquid
- Leaderboards
- MCP
- Blockchain
---
