---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: probed
name: Antinuous Authentication
name_suffix: Authentication
oauth_flows: []
overview: Antinuous declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Antinuous
provider_slug: antinuous
scheme_count: 4
schemes:
- applies_to:
  - https://antinuous.com/mcp
  - https://antinuous.com/a2a
  authorization_endpoint: https://auth.antinuous.com/oauth2/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  device_authorization_endpoint: https://auth.antinuous.com/oauth2/device_authorization
  evidence: https://antinuous.com/.well-known/oauth-protected-resource/mcp names auth.antinuous.com as the authorization server for https://antinuous.com/mcp; the platform page says "Your agent signs in with your Antinuous account."
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  - urn:ietf:params:oauth:grant-type:token-exchange
  introspection_endpoint: https://auth.antinuous.com/oauth2/introspection
  issuer: https://auth.antinuous.com
  jwks_uri: https://auth.antinuous.com/oauth2/jwks
  name: antinuous-oauth2
  pkce: S256
  registration_endpoint: https://auth.antinuous.com/oauth2/register
  revocation_endpoint: https://auth.antinuous.com/oauth2/revoke
  token_endpoint: https://auth.antinuous.com/oauth2/token
  type: oauth2
- name: openid-connect
  note: The OIDC document also lists client_credentials among its grant types; the RFC 8414 document does not.
  openIdConnectUrl: https://auth.antinuous.com/.well-known/openid-configuration
  type: openIdConnect
- description: Agents register an identity (anonymous, or service_auth with a user email and claim ceremony) and exchange the assertion for an access token. The doc says the access token is "short-lived (~5 minutes)".
  docs: https://auth.antinuous.com/agent/auth.md
  grant_type: urn:ietf:params:oauth:grant-type:jwt-bearer
  name: agent-identity-assertion
  type: oauth2
- applies_to:
  - https://api.antinuous.com/mcp/monitor
  description: '"Add this URL to any MCP client and send your Monitor token as a bearer token." Tokens are created in Settings.'
  docs: https://antinuous.com/monitor
  name: monitor-token
  scheme: bearer
  type: http
slug: antinuous-authentication
source_filename: antinuous-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: https://auth.antinuous.com/.well-known/oauth-authorization-server\ndocs: https://auth.antinuous.com/agent/auth.md\ndocs_pages:\n- https://antinuous.com/platform\n- https://antinuous.com/monitor\n- https://auth.antinuous.com/agent/auth.md\nschemes:\n- name: antinuous-oauth2\n  type: oauth2\n  applies_to: [https://antinuous.com/mcp, https://antinuous.com/a2a]\n  issuer: https://auth.antinuous.com\n  authorization_endpoint: https://auth.antinuous.com/oauth2/authorize\n  token_endpoint: https://auth.antinuous.com/oauth2/token\n  device_authorization_endpoint: https://auth.antinuous.com/oauth2/device_authorization\n  registration_endpoint: https://auth.antinuous.com/oauth2/register\n  revocation_endpoint: https://auth.antinuous.com/oauth2/revoke\n  introspection_endpoint: https://auth.antinuous.com/oauth2/introspection\n  jwks_uri: https://auth.antinuous.com/oauth2/jwks\n  grant_types: [authorization_code, refresh_token, 'urn:ietf:params:oauth:grant-type:device_code',\
  \ 'urn:ietf:params:oauth:grant-type:token-exchange']\n  pkce: S256\n  client_id_metadata_document_supported: true\n  bearer_methods: [header]\n  evidence: https://antinuous.com/.well-known/oauth-protected-resource/mcp names auth.antinuous.com as the authorization server for https://antinuous.com/mcp; the platform page says \"Your agent signs in with your Antinuous account.\"\n- name: openid-connect\n  type: openIdConnect\n  openIdConnectUrl: https://auth.antinuous.com/.well-known/openid-configuration\n  note: The OIDC document also lists client_credentials among its grant types; the RFC 8414 document does not.\n- name: agent-identity-assertion\n  type: oauth2\n  grant_type: urn:ietf:params:oauth:grant-type:jwt-bearer\n  docs: https://auth.antinuous.com/agent/auth.md\n  description: Agents register an identity (anonymous, or service_auth with a user email and claim ceremony) and exchange the assertion for an access token. The doc says the access token is \"short-lived (~5 minutes)\".\n\
  - name: monitor-token\n  type: http\n  scheme: bearer\n  applies_to: [https://api.antinuous.com/mcp/monitor]\n  description: '\"Add this URL to any MCP client and send your Monitor token as a bearer token.\" Tokens are created in Settings.'\n  docs: https://antinuous.com/monitor\nnote: No OpenAPI exists, so this was read from the published OAuth discovery documents and docs pages rather than derived. Endpoints are recorded from the metadata only; none were called.\n"
source_yaml_url: https://artifacts.apis.io/antinuous/authentication/antinuous-authentication.yml
summary_line: 4 schemes
tags:
- Company
- AI Agents
- Research
- Simulation
- Compute
- Orchestration
- Experiments
- CLI
---
