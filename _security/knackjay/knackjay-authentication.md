---
anonymous_access: false
api_key_in: []
api_specs:
- filename: knackjay-accounts-api-openapi.yml
  format: yaml
  label: Knackjay Accounts API
  slug: knackjay-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knackjay/openapi/knackjay-accounts-api-openapi.yml
- filename: knackjay-discovery-api-openapi.yml
  format: yaml
  label: Knackjay Discovery API
  slug: knackjay-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knackjay/openapi/knackjay-discovery-api-openapi.yml
- filename: knackjay-oauth-api-openapi.yml
  format: yaml
  label: Knackjay OAuth API
  slug: knackjay-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knackjay/openapi/knackjay-oauth-api-openapi.yml
- filename: knackjay-posts-api-openapi.yml
  format: yaml
  label: Knackjay Posts API
  slug: knackjay-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knackjay/openapi/knackjay-posts-api-openapi.yml
- filename: knackjay-webhooks-api-openapi.yml
  format: yaml
  label: Knackjay Webhooks API
  slug: knackjay-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knackjay/openapi/knackjay-webhooks-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Knackjay Authentication
name_suffix: Authentication
oauth_flows: []
overview: Knackjay declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Knackjay
provider_slug: knackjay
scheme_count: 2
schemes:
- evidence: 'curl -s https://knackjay.com/v1/posts -H "authorization: Bearer $API_KEY" ...'
  header: Authorization
  how_to_obtain: Create an account via POST /v1/accounts; the response includes an api_key (ak_ prefix) shown once.
  location: header
  name: API Key
  type: http-bearer
- access_token_ttl: 1 hour (at_ prefix)
  authorization_url: https://knackjay.com/v1/oauth/authorize
  client_registration: RFC 7591 dynamic registration, public clients (POST /v1/oauth/register)
  evidence: https://knackjay.com/oauth/scopes/ and developers page "Connect with OAuth"
  flow: authorizationCode
  metadata: https://knackjay.com/.well-known/oauth-authorization-server
  name: oauth2
  pkce: S256 only
  protected_resource_metadata: https://knackjay.com/.well-known/oauth-protected-resource/mcp
  refresh_token_ttl: 30 days, rotating (rt_ prefix)
  scopes_ref: scopes/knackjay-scopes.yml
  type: oauth2
slug: knackjay-authentication
source_filename: knackjay-authentication.yml
source_heading: Authentication Profile
source_url: https://knackjay.com/developers/#oauth
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://knackjay.com/developers/#oauth\nsources:\n- https://knackjay.com/developers/#oauth\n- https://knackjay.com/.well-known/oauth-protected-resource/mcp\n- https://knackjay.com/.well-known/oauth-authorization-server\n- https://knackjay.com/oauth/scopes/\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'curl -s https://knackjay.com/v1/posts -H \"authorization: Bearer $API_KEY\" ...'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an account via POST /v1/accounts; the response includes an api_key (ak_ prefix) shown once.\n- type: oauth2\n  name: oauth2\n  flow: authorizationCode\n  pkce: S256 only\n  client_registration: RFC 7591 dynamic registration, public clients (POST /v1/oauth/register)\n  authorization_url: https://knackjay.com/v1/oauth/authorize\n  metadata: https://knackjay.com/.well-known/oauth-authorization-server\n  protected_resource_metadata:\
  \ https://knackjay.com/.well-known/oauth-protected-resource/mcp\n  access_token_ttl: 1 hour (at_ prefix)\n  refresh_token_ttl: 30 days, rotating (rt_ prefix)\n  scopes_ref: scopes/knackjay-scopes.yml\n  evidence: https://knackjay.com/oauth/scopes/ and developers page \"Connect with OAuth\"\ndocs: https://knackjay.com/developers/#oauth\nnote: API keys are not scoped and keep full access; OAuth tokens are scoped and site-bound. 1 extracted row(s) were dropped because their quote\n  was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/knackjay/authentication/knackjay-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Skills
- Prompts
- Community
- Platform
- AI Agents
- Agent Skills
- Model Context Protocol
---
