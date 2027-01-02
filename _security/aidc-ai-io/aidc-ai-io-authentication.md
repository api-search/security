---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AIDC Authentication
name_suffix: Authentication
oauth_flows: []
overview: AIDC declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AIDC
provider_slug: aidc-ai-io
scheme_count: 2
schemes:
- applies_to:
  - https://aidc-ai.io/api/agent
  - https://aidc-ai.io/api/mcp
  description: Registered API key (trial key issued at https://aidc-ai.io/api-keys after sign-in). The npm MCP package reads AIDC_API_KEY and "attaches it as a Bearer credential; keys are not tool arguments." The REST run key is valid for 24 hours after it is issued.
  header: Authorization
  in: header
  name: registered-api-key
  scheme: bearer
  type: http
- applies_to:
  - https://aidc-ai.io/api/mcp/oauth
  description: OAuth 2.1 sign-in with an aidc-ai.io account (authorization code + PKCE, dynamic client registration), per the MCP server card; member sign-in uses Google, Kakao, GitHub or email.
  dynamic_client_registration: https://aidc-ai.io/api/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://aidc-ai.io/oauth/authorize
      scopes:
        mcp: MCP access with an AIDC member account
      tokenUrl: https://aidc-ai.io/api/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: member-oauth
  pkce: S256
  revocation: https://aidc-ai.io/api/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: aidc-ai-io-authentication
source_filename: aidc-ai-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: AIDC authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://aidc-ai.io/.well-known/oauth-authorization-server\n- https://aidc-ai.io/.well-known/oauth-protected-resource\n- https://aidc-ai.io/pricing\n- https://registry.npmjs.org/aidc-mcp-server\ndocs: https://aidc-ai.io/llms.txt\nschemes:\n- name: registered-api-key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to:\n  - https://aidc-ai.io/api/agent\n  - https://aidc-ai.io/api/mcp\n  description: Registered API key (trial key issued at https://aidc-ai.io/api-keys after sign-in). The npm MCP package reads AIDC_API_KEY and \"attaches it as a Bearer credential; keys are not tool arguments.\" The REST run key is valid for 24 hours after it is issued.\n- name: member-oauth\n  type: oauth2\n  applies_to:\n  - https://aidc-ai.io/api/mcp/oauth\n  flows:\n    authorizationCode:\n      authorizationUrl: https://aidc-ai.io/oauth/authorize\n      tokenUrl: https://aidc-ai.io/api/oauth/token\n\
  \      scopes:\n        mcp: MCP access with an AIDC member account\n  pkce: S256\n  dynamic_client_registration: https://aidc-ai.io/api/oauth/register\n  revocation: https://aidc-ai.io/api/oauth/revoke\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  description: OAuth 2.1 sign-in with an aidc-ai.io account (authorization code + PKCE, dynamic client registration), per the MCP server card; member sign-in uses Google, Kakao, GitHub or email.\nprotected_resources:\n- resource: https://aidc-ai.io/api/mcp\n  metadata: https://aidc-ai.io/.well-known/oauth-protected-resource\n- resource: https://aidc-ai.io/api/mcp/oauth\n  metadata: https://aidc-ai.io/.well-known/oauth-protected-resource/api/mcp/oauth\n"
source_yaml_url: https://artifacts.apis.io/aidc-ai-io/authentication/aidc-ai-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Data Centers
- Data Center Design
- Infrastructure
- MCP
- Engineering
- Power and Cooling
- South Korea
---
