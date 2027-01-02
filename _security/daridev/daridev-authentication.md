---
anonymous_access: false
api_key_in: []
api_specs:
- filename: daridev-openapi-generated.yml
  format: yaml
  label: Dari Router and Link API
  slug: daridev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daridev/openapi/_ae-authored/daridev-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: Dari Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dari declares 6 security scheme(s) across its OpenAPI definitions.
provider_name: Dari
provider_slug: daridev
scheme_count: 6
schemes:
- env_var: DARI_ROUTING_API_KEY
  name: Routing API key
  prefix: dari_
  scheme: bearer
  type: http
  use: Requests sent to a router endpoint (https://routing.dari.dev/v1, model "dari/routing").
- env_var: DARI_API_KEY
  name: Management API key
  prefix: dari_
  scheme: bearer
  type: http
  use: Manage routers, read model activity, manage credentials, evals, API keys, and organization access (api.dari.dev). The CLI uses it in place of a browser login.
- env_var: DARI_GATEWAY_KEY
  name: Gateway key
  scheme: bearer
  type: http
  use: Only for a self-hosted gateway; you choose it and Dari never issues one.
- client_auth: Server apps use HTTP Basic (client ID as username, client secret as password) on /v1/link/token, /v1/link/revoke; public clients send client_id in the form.
  flows:
    authorizationCode:
      authorizationUrl: https://routing.dari.dev/v1/link/authorize
      pkce: S256 required for public clients
      scopes:
        route: the only scope
      tokenUrl: https://routing.dari.dev/v1/link/token
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:token-exchange
  name: Dari Link OAuth 2.0
  note: Link access tokens are sent as Bearer on model requests; child tokens (token exchange) last up to 12 hours and are locked to named models.
  token_prefixes:
    child_token: dlk_ct_
    refresh_token: dlk_rt_
  type: oauth2
- name: Personal key
  scheme: bearer
  type: http
  use: Grant management on hosted Dari (e.g. DELETE /v1/link/grants/{grant_id}); not a Link app access token.
- name: Dashboard login
  type: interactive
  use: dari auth login, interactive account, organization and billing workflows.
slug: daridev-authentication
source_filename: daridev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Dari authentication\ngenerated: '2026-12-15'\nmethod: searched\nsource: https://docs.dari.dev/authentication\ndocs: https://docs.dari.dev/authentication\nschemes:\n- name: Routing API key\n  type: http\n  scheme: bearer\n  env_var: DARI_ROUTING_API_KEY\n  prefix: dari_\n  use: Requests sent to a router endpoint (https://routing.dari.dev/v1, model \"dari/routing\").\n- name: Management API key\n  type: http\n  scheme: bearer\n  env_var: DARI_API_KEY\n  prefix: dari_\n  use: Manage routers, read model activity, manage credentials, evals, API keys, and organization access (api.dari.dev). The CLI uses it in place of a browser login.\n- name: Gateway key\n  type: http\n  scheme: bearer\n  env_var: DARI_GATEWAY_KEY\n  use: Only for a self-hosted gateway; you choose it and Dari never issues one.\n- name: Dari Link OAuth 2.0\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://routing.dari.dev/v1/link/authorize\n      tokenUrl: https://routing.dari.dev/v1/link/token\n\
  \      pkce: S256 required for public clients\n      scopes:\n        route: the only scope\n  token_prefixes:\n    refresh_token: dlk_rt_\n    child_token: dlk_ct_\n  client_auth: Server apps use HTTP Basic (client ID as username, client secret as password) on /v1/link/token, /v1/link/revoke; public clients send client_id in the form.\n  grant_types:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:token-exchange\n  note: Link access tokens are sent as Bearer on model requests; child tokens (token exchange) last up to 12 hours and are locked to named models.\n- name: Personal key\n  type: http\n  scheme: bearer\n  use: Grant management on hosted Dari (e.g. DELETE /v1/link/grants/{grant_id}); not a Link app access token.\n- name: Dashboard login\n  type: interactive\n  use: dari auth login, interactive account, organization and billing workflows.\nrelated_docs:\n- https://docs.dari.dev/api-keys\n- https://docs.dari.dev/link/cli\n- https://docs.dari.dev/link/reference/revoke\n"
source_yaml_url: https://artifacts.apis.io/daridev/authentication/daridev-authentication.yml
summary_line: 6 schemes
tags:
- Company
- Artificial Intelligence
- LLM Routing
- Model Router
- Coding Agents
- AI Gateway
- Developer Tools
- OpenAI-Compatible
---
