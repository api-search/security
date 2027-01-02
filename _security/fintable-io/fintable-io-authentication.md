---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fintable-io-accounts-api-openapi.yml
  format: yaml
  label: Fintable Accounts API
  slug: fintable-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-accounts-api-openapi.yml
- filename: fintable-io-categorizer-api-openapi.yml
  format: yaml
  label: Fintable Categorizer API
  slug: fintable-io-categorizer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-categorizer-api-openapi.yml
- filename: fintable-io-connections-api-openapi.yml
  format: yaml
  label: Fintable Connections API
  slug: fintable-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-connections-api-openapi.yml
- filename: fintable-io-docs-api-openapi.yml
  format: yaml
  label: Fintable Docs API
  slug: fintable-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-docs-api-openapi.yml
- filename: fintable-io-feedback-api-openapi.yml
  format: yaml
  label: Fintable Feedback API
  slug: fintable-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-feedback-api-openapi.yml
- filename: fintable-io-guide-api-openapi.yml
  format: yaml
  label: Fintable Guide API
  slug: fintable-io-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-guide-api-openapi.yml
- filename: fintable-io-institutions-api-openapi.yml
  format: yaml
  label: Fintable Institutions API
  slug: fintable-io-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-institutions-api-openapi.yml
- filename: fintable-io-integrations-api-openapi.yml
  format: yaml
  label: Fintable Integrations API
  slug: fintable-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-integrations-api-openapi.yml
- filename: fintable-io-me-api-openapi.yml
  format: yaml
  label: Fintable Me API
  slug: fintable-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-me-api-openapi.yml
- filename: fintable-io-openapi-json-api-openapi.yml
  format: yaml
  label: Fintable Openapi.json API
  slug: fintable-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-openapi-json-api-openapi.yml
- filename: fintable-io-prices-api-openapi.yml
  format: yaml
  label: Fintable Prices API
  slug: fintable-io-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-prices-api-openapi.yml
- filename: fintable-io-rates-api-openapi.yml
  format: yaml
  label: Fintable Rates API
  slug: fintable-io-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-rates-api-openapi.yml
- filename: fintable-io-sync-api-openapi.yml
  format: yaml
  label: Fintable Sync API
  slug: fintable-io-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-sync-api-openapi.yml
- filename: fintable-io-transactions-api-openapi.yml
  format: yaml
  label: Fintable Transactions API
  slug: fintable-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-transactions-api-openapi.yml
- filename: fintable-io-workspace-api-openapi.yml
  format: yaml
  label: Fintable Workspace API
  slug: fintable-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-workspace-api-openapi.yml
- filename: fintable-io-workspaces-api-openapi.yml
  format: yaml
  label: Fintable Workspaces API
  slug: fintable-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-workspaces-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Fintable Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Fintable secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Fintable
provider_slug: fintable-io
scheme_count: 2
schemes:
- description: Personal Access Token or OAuth access token.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/fintable-io-openapi.yml
  type: http
- flows:
  - authorizationUrl: https://fintable.io/oauth/authorize
    flow: authorizationCode
    scopes: 3
    tokenUrl: https://fintable.io/oauth/token
  name: oauth2
  sources:
  - openapi/fintable-io-openapi.yml
  type: oauth2
slug: fintable-io-authentication
source_filename: fintable-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://fintable.io/docs#authentication\n- openapi/fintable-io-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Personal Access Token or OAuth access token.\n  sources:\n  - openapi/fintable-io-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://fintable.io/oauth/authorize\n    tokenUrl: https://fintable.io/oauth/token\n    scopes: 3\n  sources:\n  - openapi/fintable-io-openapi.yml\ndocs: https://fintable.io/docs#authentication\ndetails:\n  personal_access_tokens:\n    where: https://fintable.io/dash/v2/api\n    lifetime: Tokens are valid for 1 year\n    scopes:\n    - read\n    - write\n    header: 'Authorization: Bearer YOUR_TOKEN'\n    revocation: Revocation takes effect immediately.\n  oauth2:\n    grant: Authorization Code + PKCE is the\
  \ supported grant.\n    authorize: https://fintable.io/oauth/authorize\n    token: https://fintable.io/oauth/token\n    dynamic_client_registration: https://fintable.io/oauth/register\n    discovery: https://fintable.io/.well-known/oauth-authorization-server\n    token_lifetimes: Access tokens last 1 hour; refresh tokens last 30 days.\n    code_challenge_methods:\n    - S256\n"
source_yaml_url: https://artifacts.apis.io/fintable-io/authentication/fintable-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Personal Finance
- Open Banking
- Bank Data Aggregation
- Spreadsheets
- Transaction
- MCP
- Fintech
---
