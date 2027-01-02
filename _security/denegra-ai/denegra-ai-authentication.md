---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Denegra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Denegra declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Denegra
provider_slug: denegra-ai
scheme_count: 1
schemes:
- applies_to: https://taskthread.denegra.ai/mcp
  authorizationUrl: https://taskthread.denegra.ai/oauth/authorize
  bearer_methods:
  - header
  flow: authorizationCode
  name: taskthread_oauth
  pkce: S256
  refresh: true
  registrationUrl: https://taskthread.denegra.ai/oauth/register
  revocationUrl: https://taskthread.denegra.ai/oauth/revoke
  scopes:
  - taskthread
  - taskflow
  - offline_access
  tokenUrl: https://taskthread.denegra.ai/oauth/token
  type: oauth2
slug: denegra-ai-authentication
source_filename: denegra-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://taskthread.denegra.ai/.well-known/oauth-authorization-server\n- https://taskthread.denegra.ai/.well-known/oauth-protected-resource\n- https://taskthread.denegra.ai/llms.txt\ndocs: https://taskthread.denegra.ai/llms.txt\nsummary: 'Taskthread MCP server uses OAuth 2.1 authorization code with PKCE (S256), public clients (token_endpoint_auth_methods_supported:\n  none) and open dynamic client registration (RFC 7591); bearer token in the Authorization header. The user can limit a connected\n  app to chosen boards and revoke it from Profile -> Connected apps.'\nschemes:\n- name: taskthread_oauth\n  type: oauth2\n  flow: authorizationCode\n  authorizationUrl: https://taskthread.denegra.ai/oauth/authorize\n  tokenUrl: https://taskthread.denegra.ai/oauth/token\n  registrationUrl: https://taskthread.denegra.ai/oauth/register\n  revocationUrl: https://taskthread.denegra.ai/oauth/revoke\n  pkce: S256\n  refresh: true\n  scopes:\n\
  \  - taskthread\n  - taskflow\n  - offline_access\n  bearer_methods:\n  - header\n  applies_to: https://taskthread.denegra.ai/mcp\n"
source_yaml_url: https://artifacts.apis.io/denegra-ai/authentication/denegra-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- MCP
- Task Management
- Productivity
- AI Agents
- Healthcare
- Sovereign AI
---
