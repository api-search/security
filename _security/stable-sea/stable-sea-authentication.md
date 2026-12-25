---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stable-sea-accounts-api-openapi.yml
  format: yaml
  label: Stable Sea Accounts API
  slug: stable-sea-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-accounts-api-openapi.yml
- filename: stable-sea-automations-api-openapi.yml
  format: yaml
  label: Stable Sea Automations API
  slug: stable-sea-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-automations-api-openapi.yml
- filename: stable-sea-balances-and-portfolio-api-openapi.yml
  format: yaml
  label: Stable Sea Balances and portfolio API
  slug: stable-sea-balances-and-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-balances-and-portfolio-api-openapi.yml
- filename: stable-sea-bank-accounts-api-openapi.yml
  format: yaml
  label: Stable Sea Bank accounts API
  slug: stable-sea-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-bank-accounts-api-openapi.yml
- filename: stable-sea-controls-api-openapi.yml
  format: yaml
  label: Stable Sea Controls API
  slug: stable-sea-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-controls-api-openapi.yml
- filename: stable-sea-deposits-and-funding-api-openapi.yml
  format: yaml
  label: Stable Sea Deposits and funding API
  slug: stable-sea-deposits-and-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-deposits-and-funding-api-openapi.yml
- filename: stable-sea-destination-changes-api-openapi.yml
  format: yaml
  label: Stable Sea Destination changes API
  slug: stable-sea-destination-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-destination-changes-api-openapi.yml
- filename: stable-sea-events-and-webhooks-api-openapi.yml
  format: yaml
  label: Stable Sea Events and webhooks API
  slug: stable-sea-events-and-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-events-and-webhooks-api-openapi.yml
- filename: stable-sea-external-wallets-api-openapi.yml
  format: yaml
  label: Stable Sea External wallets API
  slug: stable-sea-external-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-external-wallets-api-openapi.yml
- filename: stable-sea-notifications-api-openapi.yml
  format: yaml
  label: Stable Sea Notifications API
  slug: stable-sea-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-notifications-api-openapi.yml
- filename: stable-sea-statements-api-openapi.yml
  format: yaml
  label: Stable Sea Statements API
  slug: stable-sea-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-statements-api-openapi.yml
- filename: stable-sea-swaps-api-openapi.yml
  format: yaml
  label: Stable Sea Swaps API
  slug: stable-sea-swaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-swaps-api-openapi.yml
- filename: stable-sea-trading-api-openapi.yml
  format: yaml
  label: Stable Sea Trading API
  slug: stable-sea-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-trading-api-openapi.yml
- filename: stable-sea-transactions-api-openapi.yml
  format: yaml
  label: Stable Sea Transactions API
  slug: stable-sea-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-transactions-api-openapi.yml
- filename: stable-sea-withdrawals-api-openapi.yml
  format: yaml
  label: Stable Sea Withdrawals API
  slug: stable-sea-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-withdrawals-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Stable Sea Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stable Sea secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Stable Sea
provider_slug: stable-sea
scheme_count: 3
schemes:
- description: 'Automated integrations use Authorization: Bearer <key>. Secret keys: sk_test_ (Sandbox only, https://sandbox-api.stablesea.com) and sk_live_ (production only, https://api.stablesea.com). Keys are created in Stable Sea Terminal with explicit permissions.'
  key_prefixes:
    live: sk_live_
    test: sk_test_
  name: BearerAuth
  permissions:
  - accounts:read
  - investments:automations_write
  - investments:btc_write
  - investments:read
  - investments:write
  - money:bank_accounts_sensitive_read
  - money:bank_accounts_write
  - money:deposits_write
  - money:external_wallets_write
  - money:read
  - money:statements_write
  - money:swaps_write
  - money:withdrawals_write
  - notifications:read
  - webhooks:read
  - webhooks:write
  scheme: bearer
  sources:
  - openapi/stable-sea-openapi.yml
  type: http
- applies_to:
  - https://api.stablesea.com/mcp
  - https://sandbox-api.stablesea.com/mcp
  description: Stable Sea MCP uses an OAuth authorization-code flow with PKCE, consented in Terminal by a member with Manage API Keys permission. Access tokens expire after 15 minutes; refresh tokens rotate on use; a connection has a 30-day absolute lifetime.
  name: MCP OAuth
  scopes:
  - customer.read
  - customer.trade
  - customer.trade_btc
  - customer.withdraw
  - customer.sensitive_read
  source: https://docs.stablesea.com/api/guides/mcp-reference
  type: oauth2
- description: Member (business-session) operations use Terminal session cookies; a server or script cannot start a member session (sign-in from code returns 400 bot_challenge_required). Not usable for automation.
  name: Member session
  source: https://docs.stablesea.com/api/guides/member-sessions
  type: cookie
slug: stable-sea-authentication
source_filename: stable-sea-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.stablesea.com/api/guides/api-basics\ndocs: https://docs.stablesea.com/api/guides/api-basics\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/stable-sea-openapi.yml\n  description: 'Automated integrations use Authorization: Bearer <key>. Secret keys: sk_test_ (Sandbox only, https://sandbox-api.stablesea.com)\n    and sk_live_ (production only, https://api.stablesea.com). Keys are created in Stable Sea Terminal with explicit\n    permissions.'\n  key_prefixes:\n    test: sk_test_\n    live: sk_live_\n  permissions:\n  - accounts:read\n  - investments:automations_write\n  - investments:btc_write\n  - investments:read\n  - investments:write\n  - money:bank_accounts_sensitive_read\n  - money:bank_accounts_write\n  - money:deposits_write\n  - money:external_wallets_write\n  - money:read\n  - money:statements_write\n  - money:swaps_write\n\
  \  - money:withdrawals_write\n  - notifications:read\n  - webhooks:read\n  - webhooks:write\n- name: MCP OAuth\n  type: oauth2\n  applies_to:\n  - https://api.stablesea.com/mcp\n  - https://sandbox-api.stablesea.com/mcp\n  description: Stable Sea MCP uses an OAuth authorization-code flow with PKCE, consented in Terminal by a member\n    with Manage API Keys permission. Access tokens expire after 15 minutes; refresh tokens rotate on use; a connection\n    has a 30-day absolute lifetime.\n  scopes:\n  - customer.read\n  - customer.trade\n  - customer.trade_btc\n  - customer.withdraw\n  - customer.sensitive_read\n  source: https://docs.stablesea.com/api/guides/mcp-reference\n- name: Member session\n  type: cookie\n  description: Member (business-session) operations use Terminal session cookies; a server or script cannot start\n    a member session (sign-in from code returns 400 bot_challenge_required). Not usable for automation.\n  source: https://docs.stablesea.com/api/guides/member-sessions\n\
  docs_additional:\n- https://docs.stablesea.com/api/guides/member-sessions\n- https://docs.stablesea.com/api/guides/mcp-reference\n"
source_yaml_url: https://artifacts.apis.io/stable-sea/authentication/stable-sea-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- Stablecoins
- Payments
- Treasury Management
- Cash Management
- Digital Assets
- Tokenized Funds
- Fintech
---
