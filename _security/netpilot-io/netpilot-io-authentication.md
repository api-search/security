---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: NetPilot Authentication
name_suffix: Authentication
oauth_flows: []
overview: NetPilot declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: NetPilot
provider_slug: netpilot-io
scheme_count: 1
schemes:
- authorization_endpoint: https://clerk.netpilot.io/oauth/authorize
  authorization_server: https://clerk.netpilot.io
  bearer_methods:
  - header
  evidence: GET https://agent.netpilot.io/.well-known/oauth-protected-resource/mcp 200; GET https://clerk.netpilot.io/.well-known/oauth-authorization-server 200; MCP POST unauthenticated 401 invalid_token
  flows:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  name: NetPilot OAuth (MCP)
  pkce:
  - S256
  registration_endpoint: https://clerk.netpilot.io/oauth/register
  resource_metadata: https://agent.netpilot.io/.well-known/oauth-protected-resource/mcp
  scopes:
  - netpilot:agent
  - offline_access
  token_endpoint: https://clerk.netpilot.io/oauth/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - none
  - client_secret_post
  type: oauth2
slug: netpilot-io-authentication
source_filename: netpilot-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.netpilot.io/docs/agent-route\n- https://agent.netpilot.io/.well-known/oauth-protected-resource/mcp\n- https://clerk.netpilot.io/.well-known/oauth-authorization-server\ndocs: https://www.netpilot.io/docs/agent-route\nsummary: 'The only public programmatic surface is the remote MCP server at https://agent.netpilot.io/mcp, an OAuth\n  2.0 protected resource (RFC 9728 metadata) whose authorization server is Clerk at clerk.netpilot.io. No API key:\n  \"No API key is needed.\"'\nschemes:\n- name: NetPilot OAuth (MCP)\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  authorization_server: https://clerk.netpilot.io\n  authorization_endpoint: https://clerk.netpilot.io/oauth/authorize\n  token_endpoint: https://clerk.netpilot.io/oauth/token\n  registration_endpoint: https://clerk.netpilot.io/oauth/register\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n\
  \  - client_secret_basic\n  - none\n  - client_secret_post\n  bearer_methods:\n  - header\n  scopes:\n  - netpilot:agent\n  - offline_access\n  resource_metadata: https://agent.netpilot.io/.well-known/oauth-protected-resource/mcp\n  evidence: GET https://agent.netpilot.io/.well-known/oauth-protected-resource/mcp 200; GET https://clerk.netpilot.io/.well-known/oauth-authorization-server\n    200; MCP POST unauthenticated 401 invalid_token\n"
source_yaml_url: https://artifacts.apis.io/netpilot-io/authentication/netpilot-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Networking
- Network Automation
- Network Labs
- MCP
- AI Agents
- Containerlab
- Network Emulation
---
