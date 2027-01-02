---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: probed
name: NotPeople Authentication
name_suffix: Authentication
oauth_flows: []
overview: NotPeople declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: NotPeople
provider_slug: notpeople-ai
scheme_count: 4
schemes:
- applies_to:
  - https://notpeople.ai/mcp
  - https://celebex.notpeople.ai/mcp
  evidence: 'auth.md: "Connect to https://notpeople.ai/mcp (Streamable HTTP) and call the tools. Send no `Authorization` header and no key."'
  name: anonymous
  type: none
- applies_to:
  - https://aicb.notpeople.ai/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://aicb.notpeople.ai/oauth/authorize
      refreshUrl: https://aicb.notpeople.ai/oauth/token
      scopes:
        aicb: Access to the AICB (NotPeople MCP) workspace
      tokenUrl: https://aicb.notpeople.ai/oauth/token
  name: aicb-oauth2
  pkce: S256
  registration_endpoint: https://aicb.notpeople.ai/oauth/register
  revocation_endpoint: https://aicb.notpeople.ai/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to:
  - https://aicb.notpeople.ai/mcp
  env_vars:
  - NOTPEOPLE_KEY
  evidence: 'Setup guide: codex mcp add notpeople --url https://aicb.notpeople.ai/mcp --bearer-token-env-var NOTPEOPLE_KEY; key generated after Sign in with Google at app.aicb.notpeople.ai'
  name: aicb-personal-key
  scheme: bearer
  type: http
- applies_to:
  - https://celebex.notpeople.ai/mcp/account
  bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://celebex.notpeople.ai/api/oauth/authorize
      scopes: {}
      tokenUrl: https://celebex.notpeople.ai/api/oauth/token
  name: celebex-oauth2
  note: OAuth with the brand's Celebex login (celebex llms.txt).
  registration_endpoint: https://celebex.notpeople.ai/api/oauth/register
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: notpeople-ai-authentication
source_filename: notpeople-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://notpeople.ai/auth.md\n- https://aicb.notpeople.ai/.well-known/oauth-authorization-server\n- https://aicb.notpeople.ai/.well-known/oauth-protected-resource/mcp\n- https://celebex.notpeople.ai/.well-known/oauth-authorization-server\n- https://celebex.notpeople.ai/.well-known/oauth-protected-resource/mcp/account\n- https://notpeople.ai/mcp/setup\ndocs: https://notpeople.ai/auth.md\nsummary: The free NotPeople Tools MCP and the public Celebex MCP are anonymous. The paid NotPeople MCP (aicb.notpeople.ai/mcp) and the Celebex brand account MCP (celebex.notpeople.ai/mcp/account) are OAuth\n  2.0 protected resources advertising RFC 9728 metadata; the paid MCP also accepts a personal bearer key minted after Google sign-in.\nschemes:\n- name: anonymous\n  type: none\n  applies_to:\n  - https://notpeople.ai/mcp\n  - https://celebex.notpeople.ai/mcp\n  evidence: 'auth.md: \"Connect to https://notpeople.ai/mcp (Streamable HTTP)\
  \ and call the tools. Send no `Authorization` header and no key.\"'\n- name: aicb-oauth2\n  type: oauth2\n  applies_to:\n  - https://aicb.notpeople.ai/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://aicb.notpeople.ai/oauth/authorize\n      tokenUrl: https://aicb.notpeople.ai/oauth/token\n      refreshUrl: https://aicb.notpeople.ai/oauth/token\n      scopes:\n        aicb: Access to the AICB (NotPeople MCP) workspace\n  pkce: S256\n  registration_endpoint: https://aicb.notpeople.ai/oauth/register\n  revocation_endpoint: https://aicb.notpeople.ai/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  client_id_metadata_document_supported: true\n  bearer_methods:\n  - header\n- name: aicb-personal-key\n  type: http\n  scheme: bearer\n  applies_to:\n  - https://aicb.notpeople.ai/mcp\n  evidence: 'Setup guide: codex mcp add notpeople --url https://aicb.notpeople.ai/mcp --bearer-token-env-var NOTPEOPLE_KEY; key generated after Sign in with Google at app.aicb.notpeople.ai'\n\
  \  env_vars:\n  - NOTPEOPLE_KEY\n- name: celebex-oauth2\n  type: oauth2\n  applies_to:\n  - https://celebex.notpeople.ai/mcp/account\n  flows:\n    authorizationCode:\n      authorizationUrl: https://celebex.notpeople.ai/api/oauth/authorize\n      tokenUrl: https://celebex.notpeople.ai/api/oauth/token\n      scopes: {}\n  registration_endpoint: https://celebex.notpeople.ai/api/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  bearer_methods:\n  - header\n  note: OAuth with the brand's Celebex login (celebex llms.txt).\n"
source_yaml_url: https://artifacts.apis.io/notpeople-ai/authentication/notpeople-ai-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Influencer Marketing
- Creator Economy
- Social Media
- MCP
- X
- Reddit
- Marketplace
- AI Agents
---
