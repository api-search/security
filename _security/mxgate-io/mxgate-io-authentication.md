---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mxgate-io-account-api-openapi.yml
  format: yaml
  label: mxgate Account API
  slug: mxgate-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-account-api-openapi.yml
- filename: mxgate-io-aliases-api-openapi.yml
  format: yaml
  label: mxgate Aliases API
  slug: mxgate-io-aliases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-aliases-api-openapi.yml
- filename: mxgate-io-billing-api-openapi.yml
  format: yaml
  label: mxgate Billing API
  slug: mxgate-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-billing-api-openapi.yml
- filename: mxgate-io-connected-apps-api-openapi.yml
  format: yaml
  label: mxgate Connected apps API
  slug: mxgate-io-connected-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-connected-apps-api-openapi.yml
- filename: mxgate-io-destinations-api-openapi.yml
  format: yaml
  label: mxgate Destinations API
  slug: mxgate-io-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-destinations-api-openapi.yml
- filename: mxgate-io-domains-api-openapi.yml
  format: yaml
  label: mxgate Domains API
  slug: mxgate-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-domains-api-openapi.yml
- filename: mxgate-io-keys-api-openapi.yml
  format: yaml
  label: mxgate Keys API
  slug: mxgate-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-keys-api-openapi.yml
- filename: mxgate-io-logs-api-openapi.yml
  format: yaml
  label: mxgate Logs API
  slug: mxgate-io-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-logs-api-openapi.yml
- filename: mxgate-io-notifications-api-openapi.yml
  format: yaml
  label: mxgate Notifications API
  slug: mxgate-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-notifications-api-openapi.yml
- filename: mxgate-io-send-api-openapi.yml
  format: yaml
  label: mxgate Send API
  slug: mxgate-io-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-send-api-openapi.yml
- filename: mxgate-io-send-as-api-openapi.yml
  format: yaml
  label: mxgate Send As API
  slug: mxgate-io-send-as-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-send-as-api-openapi.yml
- filename: mxgate-io-sign-in-api-openapi.yml
  format: yaml
  label: mxgate Sign In API
  slug: mxgate-io-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-sign-in-api-openapi.yml
- filename: mxgate-io-status-api-openapi.yml
  format: yaml
  label: mxgate Status API
  slug: mxgate-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-status-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: mxgate Authentication
name_suffix: Authentication
oauth_flows: []
overview: mxgate secures its APIs with http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: mxgate
provider_slug: mxgate-io
scheme_count: 3
schemes:
- description: 'Send `Authorization: Bearer <key>`. The key is an API key (it starts with `mxg_`) or a session token from POST /v1/login/confirm (it starts with `mxs_`). The header `x-api-key: <key>` is also accepted. A session token of the website (`mxs_...`) and a token of a connected app (`mxo_...`) are sent in the same way.'
  name: bearer
  scheme: bearer
  sources:
  - openapi/mxgate-io-openapi.yml
  type: http
- description: Alternative header for the mxg_ API key (docs/authentication). Not declared as a securityScheme in openapi.json.
  header: x-api-key
  in: header
  name: x-api-key
  sources:
  - https://mxgate.io/docs/authentication
  type: apiKey
- authorizationUrl: https://mxgate.io/oauth/authorize
  description: OAuth for the hosted MCP server; issues mxo_ tokens. Docs name no scopes. Connected apps cannot make API keys or manage apps.
  flows:
  - authorization_code
  name: mcp-oauth
  pkce: S256
  public_clients: true
  registrationUrl: https://api.mxgate.io/oauth/register
  revocationUrl: https://api.mxgate.io/oauth/revoke
  scopes: []
  sources:
  - https://mxgate.io/docs/mcp
  tokenUrl: https://api.mxgate.io/oauth/token
  type: oauth2
slug: mxgate-io-authentication
source_filename: mxgate-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mxgate.io/docs/authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'Send `Authorization: Bearer <key>`. The key is an API key (it starts with `mxg_`) or a session token\n    from POST /v1/login/confirm (it starts with `mxs_`). The header `x-api-key: <key>` is also accepted. A session\n    token of the website (`mxs_...`) and a token of a connected app (`mxo_...`) are sent in the same way.'\n  sources:\n  - openapi/mxgate-io-openapi.yml\n- name: x-api-key\n  type: apiKey\n  in: header\n  header: x-api-key\n  description: Alternative header for the mxg_ API key (docs/authentication). Not declared as a securityScheme in\n    openapi.json.\n  sources:\n  - https://mxgate.io/docs/authentication\n- name: mcp-oauth\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  public_clients: true\n  authorizationUrl: https://mxgate.io/oauth/authorize\n\
  \  tokenUrl: https://api.mxgate.io/oauth/token\n  registrationUrl: https://api.mxgate.io/oauth/register\n  revocationUrl: https://api.mxgate.io/oauth/revoke\n  scopes: []\n  description: OAuth for the hosted MCP server; issues mxo_ tokens. Docs name no scopes. Connected apps cannot make\n    API keys or manage apps.\n  sources:\n  - https://mxgate.io/docs/mcp\ndocs: https://mxgate.io/docs/authentication\ndocs_related:\n- https://mxgate.io/docs/mcp\nkey_lifecycle:\n  prefix: mxg_\n  shown: once, in the signup answer, and mailed to the account address\n  rotation: POST /v1/keys/rotate (old key stops immediately)\n  recovery: POST /v1/keys/recover then /v1/keys/recover/confirm; token mxr_ works once for 60 minutes\n  sessions: mxs_ session token, 30 days\n"
source_yaml_url: https://artifacts.apis.io/mxgate-io/authentication/mxgate-io-authentication.yml
summary_line: http · 3 schemes
tags:
- Company
- Email
- Email Forwarding
- DNS
- Transactional Email
- MCP
- AI Agents
- Developer Tools
---
