---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Toven AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Toven AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Toven AI
provider_slug: tovenai
scheme_count: 2
schemes:
- applies_to: https://compliance.toven.ai/mcp
  bearer_methods_supported:
  - header
  code_challenge_methods_supported:
  - S256
  flows:
    authorizationCode:
      authorizationUrl: https://compliance.toven.ai/authorize
      refreshUrl: https://compliance.toven.ai/token
      scopes:
        mcp:tools: MCP tool access
      tokenUrl: https://compliance.toven.ai/token
  grant_types_supported:
  - authorization_code
  - refresh_token
  issuer: https://compliance.toven.ai
  name: oauth2
  note: Values read verbatim from the anonymous OAuth 2.0 authorization-server metadata (RFC 8414) and protected-resource metadata (RFC 9728). Endpoints were not called.
  registration_endpoint: https://compliance.toven.ai/register
  response_types_supported:
  - code
  revocation_endpoint: https://compliance.toven.ai/revoke
  token_endpoint_auth_methods_supported:
  - client_secret_post
  - client_secret_basic
  - none
  type: oauth2
- applies_to: https://compliance.toven.ai
  name: microsoft-sso
  note: The compliance platform login page reads "Use your corporate Microsoft account to access the compliance platform. Sign in with Microsoft". The marketing site also states "SSO / SAML - SAML & OIDC enterprise sign-on".
  type: openIdConnect
slug: tovenai-authentication
source_filename: tovenai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://compliance.toven.ai/.well-known/oauth-authorization-server\n- https://compliance.toven.ai/.well-known/oauth-protected-resource/mcp\n- https://compliance.toven.ai/mcp\n- https://compliance.toven.ai\ndocs: null\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://compliance.toven.ai/mcp\n  issuer: https://compliance.toven.ai\n  flows:\n    authorizationCode:\n      authorizationUrl: https://compliance.toven.ai/authorize\n      tokenUrl: https://compliance.toven.ai/token\n      refreshUrl: https://compliance.toven.ai/token\n      scopes:\n        mcp:tools: MCP tool access\n  grant_types_supported: [authorization_code, refresh_token]\n  response_types_supported: [code]\n  code_challenge_methods_supported: [S256]\n  token_endpoint_auth_methods_supported: [client_secret_post, client_secret_basic, none]\n  registration_endpoint: https://compliance.toven.ai/register\n  revocation_endpoint: https://compliance.toven.ai/revoke\n\
  \  bearer_methods_supported: [header]\n  note: Values read verbatim from the anonymous OAuth 2.0 authorization-server metadata (RFC 8414) and protected-resource metadata (RFC 9728). Endpoints were not called.\n- name: microsoft-sso\n  type: openIdConnect\n  applies_to: https://compliance.toven.ai\n  note: The compliance platform login page reads \"Use your corporate Microsoft account to access the compliance platform. Sign in with Microsoft\". The marketing site also states \"SSO / SAML - SAML & OIDC enterprise sign-on\".\nsummary:\n  primary: oauth2 authorization code with PKCE (S256) and dynamic client registration, for the MCP server\n  user_sign_in: Microsoft corporate account (enterprise SSO)\n  public_onboarding: false\n"
source_yaml_url: https://artifacts.apis.io/tovenai/authentication/tovenai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Compliance
- RegTech
- Financial Services
- Trade Surveillance
- Artificial Intelligence
- AI Agents
- MCP
---
