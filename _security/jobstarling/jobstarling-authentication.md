---
anonymous_access: false
api_key_in: []
api_specs:
- filename: jobstarling-accounts-api-openapi.yml
  format: yaml
  label: Jobstarling Accounts API
  slug: jobstarling-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobstarling/openapi/jobstarling-accounts-api-openapi.yml
- filename: jobstarling-discovery-api-openapi.yml
  format: yaml
  label: Jobstarling Discovery API
  slug: jobstarling-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobstarling/openapi/jobstarling-discovery-api-openapi.yml
- filename: jobstarling-oauth-api-openapi.yml
  format: yaml
  label: Jobstarling OAuth API
  slug: jobstarling-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobstarling/openapi/jobstarling-oauth-api-openapi.yml
- filename: jobstarling-posts-api-openapi.yml
  format: yaml
  label: Jobstarling Posts API
  slug: jobstarling-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobstarling/openapi/jobstarling-posts-api-openapi.yml
- filename: jobstarling-webhooks-api-openapi.yml
  format: yaml
  label: Jobstarling Webhooks API
  slug: jobstarling-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobstarling/openapi/jobstarling-webhooks-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Jobstarling Authentication
name_suffix: Authentication
oauth_flows: []
overview: Jobstarling declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Jobstarling
provider_slug: jobstarling
scheme_count: 2
schemes:
- description: 'API key from POST /v1/accounts. Not scoped: full access to its account.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/jobstarling-openapi.yml
  type: http
- description: 'OAuth 2.1 for MCP clients: authorization code with PKCE (S256 only), public clients registered with RFC 7591, opaque access tokens (one hour) and rotating refresh tokens (30 days). Per site: the issuer is https://<domain> and tokens work only there; the URLs below are yawplet.com''s, and each site''s openapi-site.yml carries its own. Send the access token as Authorization: Bearer.'
  flows:
  - authorizationUrl: https://jobstarling.com/v1/oauth/authorize
    flow: authorizationCode
    scopes: 5
    tokenUrl: https://jobstarling.com/v1/oauth/token
  name: oauth2
  sources:
  - openapi/jobstarling-openapi.yml
  type: oauth2
slug: jobstarling-authentication
source_filename: jobstarling-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: searched\nsource:\n- https://jobstarling.com/developers/\n- https://jobstarling.com/.well-known/oauth-authorization-server\n- https://jobstarling.com/oauth/scopes/\n- openapi/jobstarling-openapi.yml\nsummary: 'Bearer API key (ak_ prefix, unscoped, full account access; obtained from POST /v1/accounts) or OAuth 2.1\n  access token (at_ prefix, scoped) for MCP clients: authorization code with PKCE S256, dynamic client registration\n  (RFC 7591), one-hour opaque access tokens and rotating 30-day refresh tokens. Tokens are per site; issuer is the\n  site domain.'\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'API key from POST /v1/accounts. Not scoped: full access to its account.'\n  sources:\n  - openapi/jobstarling-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://jobstarling.com/v1/oauth/authorize\n    tokenUrl: https://jobstarling.com/v1/oauth/token\n\
  \    scopes: 5\n  description: 'OAuth 2.1 for MCP clients: authorization code with PKCE (S256 only), public clients registered with\n    RFC 7591, opaque access tokens (one hour) and rotating refresh tokens (30 days). Per site: the issuer is https://<domain>\n    and tokens work only there; the URLs below are yawplet.com''s, and each site''s openapi-site.yml carries its\n    own. Send the access token as Authorization: Bearer.'\n  sources:\n  - openapi/jobstarling-openapi.yml\ndocs: https://jobstarling.com/developers/#oauth\ndiscovery:\n  authorization_server_metadata: https://jobstarling.com/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://jobstarling.com/.well-known/oauth-protected-resource/mcp\nhuman_in_the_loop: 'Account-owner actions (email verification, card, top-up, auto-recharge, account deletion) are\n  returned as account_url with for_human: true for the agent to hand to its human.'\n"
source_yaml_url: https://artifacts.apis.io/jobstarling/authentication/jobstarling-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Jobs
- Job Board
- Hiring
- Pay Transparency
- AI Agents
- MCP
---
