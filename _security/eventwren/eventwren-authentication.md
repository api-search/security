---
anonymous_access: false
api_key_in: []
api_specs:
- filename: eventwren-accounts-api-openapi.yml
  format: yaml
  label: Eventwren Accounts API
  slug: eventwren-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventwren/openapi/eventwren-accounts-api-openapi.yml
- filename: eventwren-discovery-api-openapi.yml
  format: yaml
  label: Eventwren Discovery API
  slug: eventwren-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventwren/openapi/eventwren-discovery-api-openapi.yml
- filename: eventwren-posts-api-openapi.yml
  format: yaml
  label: Eventwren Posts API
  slug: eventwren-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventwren/openapi/eventwren-posts-api-openapi.yml
- filename: eventwren-webhooks-api-openapi.yml
  format: yaml
  label: Eventwren Webhooks API
  slug: eventwren-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventwren/openapi/eventwren-webhooks-api-openapi.yml
- filename: eventwren-oauth-api-openapi.yml
  format: yaml
  label: Eventwren OAuth API
  slug: eventwren-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventwren/openapi/eventwren-oauth-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Eventwren Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Eventwren secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Eventwren
provider_slug: eventwren
scheme_count: 2
schemes:
- description: 'API key from POST /v1/accounts. Not scoped: full access to its account.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/eventwren-accounts-api-openapi.yml
  - openapi/eventwren-discovery-api-openapi.yml
  - openapi/eventwren-oauth-api-openapi.yml
  - openapi/eventwren-posts-api-openapi.yml
  - openapi/eventwren-webhooks-api-openapi.yml
  type: http
- description: 'OAuth 2.1 for MCP clients: authorization code with PKCE (S256 only), public clients registered with RFC 7591, opaque access tokens (one hour) and rotating refresh tokens (30 days). Per site: the issuer is https://<domain> and tokens work only there; the URLs below are yawplet.com''s, and each site''s openapi-site.yml carries its own. Send the access token as Authorization: Bearer.'
  flows:
  - authorizationUrl: https://yawplet.com/v1/oauth/authorize
    flow: authorizationCode
    scopes: 5
    tokenUrl: https://yawplet.com/v1/oauth/token
  name: oauth2
  sources:
  - openapi/eventwren-accounts-api-openapi.yml
  - openapi/eventwren-discovery-api-openapi.yml
  - openapi/eventwren-oauth-api-openapi.yml
  - openapi/eventwren-posts-api-openapi.yml
  - openapi/eventwren-webhooks-api-openapi.yml
  type: oauth2
slug: eventwren-authentication
source_filename: eventwren-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: searched\nsource: https://eventwren.com/developers/#oauth ; openapi/eventwren-accounts-api-openapi.yml, openapi/eventwren-discovery-api-openapi.yml,\n  openapi/eventwren-oauth-api-openapi.yml, openapi/eventwren-posts-api-openapi.yml, openapi/eventwren-webhooks-api-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'API key from POST /v1/accounts. Not scoped: full access to its account.'\n  sources:\n  - openapi/eventwren-accounts-api-openapi.yml\n  - openapi/eventwren-discovery-api-openapi.yml\n  - openapi/eventwren-oauth-api-openapi.yml\n  - openapi/eventwren-posts-api-openapi.yml\n  - openapi/eventwren-webhooks-api-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://yawplet.com/v1/oauth/authorize\n    tokenUrl: https://yawplet.com/v1/oauth/token\n    scopes: 5\n \
  \ description: 'OAuth 2.1 for MCP clients: authorization code with PKCE (S256 only), public clients registered with\n    RFC 7591, opaque access tokens (one hour) and rotating refresh tokens (30 days). Per site: the issuer is https://<domain>\n    and tokens work only there; the URLs below are yawplet.com''s, and each site''s openapi-site.yml carries its\n    own. Send the access token as Authorization: Bearer.'\n  sources:\n  - openapi/eventwren-accounts-api-openapi.yml\n  - openapi/eventwren-discovery-api-openapi.yml\n  - openapi/eventwren-oauth-api-openapi.yml\n  - openapi/eventwren-posts-api-openapi.yml\n  - openapi/eventwren-webhooks-api-openapi.yml\ndocs: https://eventwren.com/developers/#oauth\nscopes_docs: https://eventwren.com/oauth/scopes/\ndiscovery:\n  protected_resource_metadata: https://eventwren.com/.well-known/oauth-protected-resource/mcp (RFC 9728)\n  authorization_server_metadata: https://eventwren.com/.well-known/oauth-authorization-server (RFC 8414)\n  issuer: https://eventwren.com\n\
  docs_notes:\n- API keys keep working exactly as before, with full access.\n- It exchanges the code at POST /v1/oauth/token for an access token (one hour) and a refresh token (30 days, rotated\n  on every use).\n- It opens /v1/oauth/authorize in your browser, with PKCE (S256).\n- 'An agent cannot approve for you: approving needs the link from your inbox.'\n- A token without the scope a tool needs gets 403 with error=\"insufficient_scope\" .\n- Revoke a token at POST /v1/oauth/revoke .\nmcp:\n  endpoint: https://eventwren.com/mcp\n  note: Clients that support OAuth need only the URL; otherwise send the API key as a bearer token.\n"
source_yaml_url: https://artifacts.apis.io/eventwren/authentication/eventwren-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Agents
- MCP
- Event
- Calendar
- Content Moderation
- Publishing
---
