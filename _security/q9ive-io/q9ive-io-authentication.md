---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Q9ive Authentication
name_suffix: Authentication
oauth_flows: []
overview: Q9ive declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Q9ive
provider_slug: q9ive-io
scheme_count: 2
schemes:
- applies_to:
  - https://olcum.q9ive.io/mcp (Q9ive Measure, "No sign-in, read-only")
  - https://mcp.q9ive.io/mcp tools check_ad_measurement_readiness / check_chatgpt_ads_readiness / q9ive_info
  name: anonymous
  source: https://www.q9ive.io/llms.txt
  type: none
- authorization_endpoint: https://mcp.q9ive.io/oauth/authorize
  bearer_methods:
  - header
  code_challenge_methods:
  - S256
  description: OAuth 2.1 (authorization code + PKCE S256, public clients, dynamic client registration) required for the ad account check-up tool (run_chatgpt_ads_checkup / run_ad_account_checkup). During sign-in the user enters brand name, report email and a read-only ChatGPT Ads API key from OpenAI Ads Manager on a Q9ive page; the key is stored encrypted and never enters the conversation.
  evidence:
  - https://mcp.q9ive.io/.well-known/oauth-protected-resource (200)
  - https://mcp.q9ive.io/.well-known/oauth-protected-resource/mcp-auth (200)
  - https://mcp.q9ive.io/.well-known/oauth-authorization-server (200)
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://mcp.q9ive.io
  name: oauth2
  protected_resources:
  - https://mcp.q9ive.io/mcp
  - https://mcp.q9ive.io/mcp-auth
  registration_endpoint: https://mcp.q9ive.io/oauth/register
  revocation_endpoint: https://mcp.q9ive.io/oauth/revoke
  scopes:
  - checkup:read
  token_endpoint: https://mcp.q9ive.io/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: q9ive-io-authentication
source_filename: q9ive-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://mcp.q9ive.io/.well-known/oauth-authorization-server\ndocs: https://www.q9ive.io/claude.html\nname: Q9ive authentication\nnote: Q9ive publishes no REST API or OpenAPI. Authentication applies to its MCP servers only. Read from the published OAuth discovery documents (GET only) and the Claude setup guide; no token, register or authorize endpoint was called.\nschemes:\n- name: anonymous\n  type: none\n  applies_to:\n  - https://olcum.q9ive.io/mcp (Q9ive Measure, \"No sign-in, read-only\")\n  - https://mcp.q9ive.io/mcp tools check_ad_measurement_readiness / check_chatgpt_ads_readiness / q9ive_info\n  source: https://www.q9ive.io/llms.txt\n- name: oauth2\n  type: oauth2\n  description: OAuth 2.1 (authorization code + PKCE S256, public clients, dynamic client registration) required for the ad account check-up tool (run_chatgpt_ads_checkup / run_ad_account_checkup). During sign-in the user enters brand name, report email and\
  \ a read-only ChatGPT Ads API key from OpenAI Ads Manager on a Q9ive page; the key is stored encrypted and never enters the conversation.\n  issuer: https://mcp.q9ive.io\n  authorization_endpoint: https://mcp.q9ive.io/oauth/authorize\n  token_endpoint: https://mcp.q9ive.io/oauth/token\n  registration_endpoint: https://mcp.q9ive.io/oauth/register\n  revocation_endpoint: https://mcp.q9ive.io/oauth/revoke\n  grant_types: [authorization_code, refresh_token]\n  code_challenge_methods: [S256]\n  token_endpoint_auth_methods: [none]\n  scopes: [checkup:read]\n  bearer_methods: [header]\n  protected_resources:\n  - https://mcp.q9ive.io/mcp\n  - https://mcp.q9ive.io/mcp-auth\n  evidence:\n  - https://mcp.q9ive.io/.well-known/oauth-protected-resource (200)\n  - https://mcp.q9ive.io/.well-known/oauth-protected-resource/mcp-auth (200)\n  - https://mcp.q9ive.io/.well-known/oauth-authorization-server (200)\n"
source_yaml_url: https://artifacts.apis.io/q9ive-io/authentication/q9ive-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Performance Marketing
- Marketing Analytics
- E-Commerce
- Advertising
- Ad Measurement
- Attribution
- MCP
---
