---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: VibeFlow Authentication
name_suffix: Authentication
oauth_flows: []
overview: VibeFlow declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: VibeFlow
provider_slug: vibeflow
scheme_count: 2
schemes:
- authorization_url: https://tool.vibeflow.ai/oauth/authorize
  default: true
  description: OAuth 2.1 with dynamic client registration and PKCE; the client is pointed at the MCP URL with no auth headers and the user approves on the VibeFlow consent page.
  dynamic_client_registration: true
  flows:
  - authorization_code
  metadata: https://tool.vibeflow.ai/.well-known/oauth-authorization-server
  name: oauth2
  pkce: S256
  protected_resource_metadata: https://tool.vibeflow.ai/.well-known/oauth-protected-resource
  registration_url: https://tool.vibeflow.ai/oauth/register
  scopes:
  - vibeflow:canvas
  token_url: https://tool.vibeflow.ai/oauth/token
  type: oauth2
- description: 'Personal API key created under Settings -> MCP, sent as Authorization: Bearer vf_mcp_...; lives until regenerated.'
  header: Authorization
  in: header
  key_prefix: vf_mcp_
  name: apiKey
  scheme: bearer
  type: http
slug: vibeflow-authentication
source_filename: vibeflow-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: VibeFlow authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://canvas-docs.vibeflow.ai/mcp/overview.md\ndocs: https://canvas-docs.vibeflow.ai/mcp/overview.md\nschemes:\n- name: oauth2\n  type: oauth2\n  default: true\n  flows:\n  - authorization_code\n  pkce: S256\n  dynamic_client_registration: true\n  authorization_url: https://tool.vibeflow.ai/oauth/authorize\n  token_url: https://tool.vibeflow.ai/oauth/token\n  registration_url: https://tool.vibeflow.ai/oauth/register\n  scopes:\n  - vibeflow:canvas\n  metadata: https://tool.vibeflow.ai/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://tool.vibeflow.ai/.well-known/oauth-protected-resource\n  description: OAuth 2.1 with dynamic client registration and PKCE; the client is pointed at the MCP URL with no auth headers and the user approves on the VibeFlow consent page.\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  key_prefix:\
  \ vf_mcp_\n  description: 'Personal API key created under Settings -> MCP, sent as Authorization: Bearer vf_mcp_...; lives until regenerated.'\napplies_to: https://tool.vibeflow.ai/mcp\n"
source_yaml_url: https://artifacts.apis.io/vibeflow/authentication/vibeflow-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Social Media
- Content Marketing
- AI Agents
- MCP
- Design
- Automation
- Y Combinator
---
