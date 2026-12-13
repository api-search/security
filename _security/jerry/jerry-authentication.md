---
anonymous_access: false
api_key_in: []
auth_types:
- oauth2
- openIdConnect
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Jerry Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Jerry secures its APIs with oauth2 and openIdConnect across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Jerry
provider_slug: jerry
scheme_count: 2
schemes:
- applies_to: https://mcp.jerry.ai/mcp
  authorization_server: https://auth-micro.prod.getjerry.com/customer
  bearer_methods:
  - header
  flow: authorizationCode
  name: JerryCustomerOAuth
  pkce: S256
  protected_resource_metadata: https://mcp.jerry.ai/.well-known/oauth-protected-resource
  refresh: Refresh tokens rotate on every use. Reusing an old one ends the whole grant.
  registration_endpoint: https://auth-micro.prod.getjerry.com/customer/oauth/register
  revocation_endpoint: https://auth-micro.prod.getjerry.com/customer/oauth/revoke
  scopes: scopes/jerry-scopes.yml
  type: oauth2
- discovery_completeness: minimal
  id_token_signing_alg_values_supported:
  - RS256
  interpretation: Only the implicit `id_token` response type is advertised and no token or authorization endpoint is published, so no authorization-code + PKCE flow is discoverable. There is no third-party client registration path and no scope vocabulary, so `scopes/` is intentionally not emitted for this provider.
  issuer: https://getjerry.com
  jwks_uri: https://getjerry.com/.well-known/jwks.json
  missing_from_discovery:
  - authorization_endpoint
  - token_endpoint
  - userinfo_endpoint
  - registration_endpoint
  - scopes_supported
  - grant_types_supported
  - claims_supported
  - code_challenge_methods_supported
  name: OpenIDConnect
  openIdConnectUrl: https://getjerry.com/.well-known/openid-configuration
  response_types_supported:
  - id_token
  sources:
  - well-known/jerry-openid-configuration.json
  subject_types_supported:
  - public
  type: openIdConnect
slug: jerry-authentication
source_filename: jerry-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: searched\nsource: https://mcp.jerry.ai/docs\ndocs: https://mcp.jerry.ai/docs#authentication\nsummary:\n  types:\n  - oauth2\n  - openIdConnect\n  api_key_in: []\n  oauth2_flows:\n  - authorizationCode\n  public_api: true\n  note: 'Jerry documents OAuth 2.1 for its remote MCP server (mcp.jerry.ai): authorization code + PKCE S256, dynamic client\n    registration, rotating refresh tokens via offline_access, RFC 7009 revocation. The getjerry.com OpenID Connect discovery\n    document recorded earlier is retained below.'\nschemes:\n- name: JerryCustomerOAuth\n  type: oauth2\n  applies_to: https://mcp.jerry.ai/mcp\n  flow: authorizationCode\n  pkce: S256\n  authorization_server: https://auth-micro.prod.getjerry.com/customer\n  registration_endpoint: https://auth-micro.prod.getjerry.com/customer/oauth/register\n  revocation_endpoint: https://auth-micro.prod.getjerry.com/customer/oauth/revoke\n  protected_resource_metadata: https://mcp.jerry.ai/.well-known/oauth-protected-resource\n\
  \  refresh: Refresh tokens rotate on every use. Reusing an old one ends the whole grant.\n  scopes: scopes/jerry-scopes.yml\n  bearer_methods:\n  - header\n- name: OpenIDConnect\n  type: openIdConnect\n  openIdConnectUrl: https://getjerry.com/.well-known/openid-configuration\n  sources:\n  - well-known/jerry-openid-configuration.json\n  issuer: https://getjerry.com\n  jwks_uri: https://getjerry.com/.well-known/jwks.json\n  response_types_supported:\n  - id_token\n  subject_types_supported:\n  - public\n  id_token_signing_alg_values_supported:\n  - RS256\n  discovery_completeness: minimal\n  missing_from_discovery:\n  - authorization_endpoint\n  - token_endpoint\n  - userinfo_endpoint\n  - registration_endpoint\n  - scopes_supported\n  - grant_types_supported\n  - claims_supported\n  - code_challenge_methods_supported\n  interpretation: Only the implicit `id_token` response type is advertised and no token or authorization endpoint is published,\n    so no authorization-code + PKCE flow\
  \ is discoverable. There is no third-party client registration path and no scope vocabulary,\n    so `scopes/` is intentionally not emitted for this provider.\ngaps:\n- No developer portal, API reference or authentication documentation is published.\n- No API keys, bearer-token, or OAuth 2.0 client credentials surface is documented.\n- Discovery omits authorization_endpoint / token_endpoint, so the OIDC document is not usable by a third-party relying party\n  as published.\nx-evidence:\n  fetched: '2026-08-04'\n  url: https://getjerry.com/.well-known/openid-configuration\n  http_status: 200\n  content_type: application/json; charset=utf-8\n"
source_yaml_url: https://artifacts.apis.io/jerry/authentication/jerry-authentication.yml
summary_line: oauth2/openIdConnect · 2 schemes
tags:
- Company
- Insurance
- Insurtech
- Auto Insurance
- Insurance Broker
- Automotive
- Consumer Finance
- MCP
- Telematics
- Mobile App
- Artificial Intelligence
---
