---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Armorer Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Armorer Labs declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Armorer Labs
provider_slug: armorer-labs
scheme_count: 2
schemes:
- applies_to: https://console.armorerlabs.com/mcp
  authorization_endpoint: https://auth.armorerlabs.com/oauth2/authorize
  authorization_server: https://auth.armorerlabs.com
  bearer_methods_supported:
  - header
  code_challenge_methods_supported:
  - S256
  device_authorization_endpoint: https://auth.armorerlabs.com/oauth2/device_authorization
  dynamic_client_registration: false
  grant_types_note: client_credentials appears in /.well-known/openid-configuration but not in /.well-known/oauth-authorization-server
  grant_types_supported:
  - authorization_code
  - client_credentials
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  - urn:ietf:params:oauth:grant-type:token-exchange
  issuer: https://auth.armorerlabs.com
  name: Armorer Console OAuth 2.0
  scopes_supported:
  - email
  - offline_access
  - openid
  - profile
  token_endpoint: https://auth.armorerlabs.com/oauth2/token
  token_endpoint_auth_methods_supported:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
- name: OpenID Connect
  openIdConnectUrl: https://auth.armorerlabs.com/.well-known/openid-configuration
  type: openIdConnect
slug: armorer-labs-authentication
source_filename: armorer-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: https://console.armorerlabs.com/.well-known/oauth-protected-resource\nname: Armorer Labs authentication\nnote: Armorer Labs publishes no API or authentication documentation. This profile is read only from the published discovery documents (GET of the RFC 9728 protected-resource document and the authorization server's RFC 8414 / OIDC metadata). No token, authorize or registration endpoint was called. The MCP endpoint answers anonymous requests with 401 (pre-flight dossier).\nschemes:\n- name: Armorer Console OAuth 2.0\n  type: oauth2\n  applies_to: https://console.armorerlabs.com/mcp\n  bearer_methods_supported:\n  - header\n  authorization_server: https://auth.armorerlabs.com\n  issuer: https://auth.armorerlabs.com\n  authorization_endpoint: https://auth.armorerlabs.com/oauth2/authorize\n  token_endpoint: https://auth.armorerlabs.com/oauth2/token\n  device_authorization_endpoint: https://auth.armorerlabs.com/oauth2/device_authorization\n\
  \  grant_types_supported:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  - urn:ietf:params:oauth:grant-type:token-exchange\n  grant_types_note: client_credentials appears in /.well-known/openid-configuration but not in /.well-known/oauth-authorization-server\n  token_endpoint_auth_methods_supported:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  code_challenge_methods_supported:\n  - S256\n  dynamic_client_registration: false\n  scopes_supported:\n  - email\n  - offline_access\n  - openid\n  - profile\n- name: OpenID Connect\n  type: openIdConnect\n  openIdConnectUrl: https://auth.armorerlabs.com/.well-known/openid-configuration\nprobes:\n- url: https://console.armorerlabs.com/.well-known/oauth-protected-resource\n  status: 200\n- url: https://auth.armorerlabs.com/.well-known/oauth-authorization-server\n  status: 200\n- url: https://auth.armorerlabs.com/.well-known/openid-configuration\n  status: 200\n"
source_yaml_url: https://artifacts.apis.io/armorer-labs/authentication/armorer-labs-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Security
- Application Security
- API Security
- AI Agents
- AI Security
- Runtime Protection
---
