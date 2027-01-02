---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wakeagents-ai-oauth-api-openapi.yml
  format: yaml
  label: Wake OAuth API
  slug: wakeagents-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wakeagents-ai/openapi/wakeagents-ai-oauth-api-openapi.yml
- filename: wakeagents-ai-wake-api-openapi.yml
  format: yaml
  label: Wake Wake API
  slug: wakeagents-ai-wake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wakeagents-ai/openapi/wakeagents-ai-wake-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Wake Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Wake secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Wake
provider_slug: wakeagents-ai
scheme_count: 3
schemes:
- description: Desk API key (wk_live_…), minted on the desk under Settings → Integrations, or received as the access token of the OAuth flow.
  name: bearer
  scheme: bearer
  sources:
  - openapi/wakeagents-ai-openapi.yml
  type: http
- description: Sign in as the site's owner (authorization code with PKCE S256; clients register at /oauth/register). The access token is a desk API key the owner can revoke.
  flows:
  - authorizationUrl: https://wakeagents.ai/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://wakeagents.ai/oauth/token
  name: oauth2
  sources:
  - openapi/wakeagents-ai-openapi.yml
  type: oauth2
- description: POST /oauth/token with grant_type=client_credentials and the desk key as the client secret returns a Bearer access token the API accepts (documented in api.md; not declared in the OpenAPI).
  flows:
  - flow: clientCredentials
    tokenUrl: https://wakeagents.ai/oauth/token
  name: client_credentials
  sources:
  - https://wakeagents.ai/wake/docs/api.md
  type: oauth2
slug: wakeagents-ai-authentication
source_filename: wakeagents-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://wakeagents.ai/wake/docs/api.md\n- https://wakeagents.ai/.well-known/oauth-protected-resource\n- openapi/wakeagents-ai-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: Desk API key (wk_live_…), minted on the desk under Settings → Integrations, or received as the access token of the OAuth flow.\n  sources:\n  - openapi/wakeagents-ai-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://wakeagents.ai/oauth/authorize\n    tokenUrl: https://wakeagents.ai/oauth/token\n    scopes: 1\n  description: Sign in as the site's owner (authorization code with PKCE S256; clients register at /oauth/register). The access token is a desk API key the owner can revoke.\n  sources:\n  - openapi/wakeagents-ai-openapi.yml\n- name: client_credentials\n  type: oauth2\n\
  \  flows:\n  - flow: clientCredentials\n    tokenUrl: https://wakeagents.ai/oauth/token\n  description: POST /oauth/token with grant_type=client_credentials and the desk key as the client secret returns a Bearer access token the API accepts (documented in api.md; not declared in the OpenAPI).\n  sources:\n  - https://wakeagents.ai/wake/docs/api.md\ndocs: https://wakeagents.ai/wake/docs/api\nkey_format:\n  prefix: wk_live_\n  note: A desk holds up to 10 active keys; each key is shown once, stored hashed and can be revoked at any time (api.md).\ndiscovery:\n  oauth_protected_resource: https://wakeagents.ai/.well-known/oauth-protected-resource\n  oauth_authorization_server: https://wakeagents.ai/.well-known/oauth-authorization-server\n  dynamic_client_registration: https://wakeagents.ai/oauth/register\n  www_authenticate: A 401 carries WWW-Authenticate naming the OAuth resource metadata.\nkeyless_routes:\n- wake_public_readiness\n- wake_public_signup\n- wake_public_mcp\n"
source_yaml_url: https://artifacts.apis.io/wakeagents-ai/authentication/wakeagents-ai-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- Agent Readiness
- Agent Analytics
- AI Agents
- MCP
- Web Analytics
- E-Commerce
- Developer Tools
---
