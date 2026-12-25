---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Dream Interpreter AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dream Interpreter AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Dream Interpreter AI
provider_slug: dreaminterpreter-ai
scheme_count: 2
schemes:
- applies_to: https://dreaminterpreter.ai/mcp
  description: 'Dream dictionary MCP server. Docs: "A free connector for Claude, ChatGPT and other AI apps. No sign-in." In ChatGPT the user is told to "pick No authentication".'
  evidence: https://dreaminterpreter.ai/connect
  name: none
  type: none
- applies_to: https://dreaminterpreter.ai/mcp/journal
  authorization_server_metadata: https://dreaminterpreter.ai/.well-known/oauth-authorization-server
  bearer_methods:
  - header
  description: Dream journal MCP server. The user signs in to Dream Interpreter AI with their email (a free account is created if needed), then allows the AI app to use the journal. Bearer token in the Authorization header, scope "journal".
  dynamic_client_registration: https://dreaminterpreter.ai/oauth/register
  evidence: https://dreaminterpreter.ai/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://dreaminterpreter.ai/oauth/authorize
      refresh: true
      scopes:
        journal: Read and write the signed-in user's private dream journal.
      tokenUrl: https://dreaminterpreter.ai/oauth/token
  name: journal-oauth2
  pkce: S256
  protected_resource_metadata: https://dreaminterpreter.ai/.well-known/oauth-protected-resource
  revocation: 'Docs: "You can disconnect it any time by signing out of all devices on your account page."'
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: dreaminterpreter-ai-authentication
source_filename: dreaminterpreter-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Dream Interpreter AI authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://dreaminterpreter.ai/connect\ndocs: https://dreaminterpreter.ai/connect\nnote: Dream Interpreter AI publishes no REST API; its programmable surface is two remote MCP servers. The\n  dictionary server needs no credentials; the journal server is an OAuth 2.0 protected resource whose metadata\n  was read (GET only) from the well-known documents below. No authentication endpoint was called.\nschemes:\n- name: none\n  type: none\n  applies_to: https://dreaminterpreter.ai/mcp\n  description: 'Dream dictionary MCP server. Docs: \"A free connector for Claude, ChatGPT and other AI apps.\n    No sign-in.\" In ChatGPT the user is told to \"pick No authentication\".'\n  evidence: https://dreaminterpreter.ai/connect\n- name: journal-oauth2\n  type: oauth2\n  applies_to: https://dreaminterpreter.ai/mcp/journal\n  description: Dream journal MCP server. The user signs in to Dream Interpreter\
  \ AI with their email (a free\n    account is created if needed), then allows the AI app to use the journal. Bearer token in the Authorization\n    header, scope \"journal\".\n  bearer_methods: [header]\n  flows:\n    authorizationCode:\n      authorizationUrl: https://dreaminterpreter.ai/oauth/authorize\n      tokenUrl: https://dreaminterpreter.ai/oauth/token\n      refresh: true\n      scopes:\n        journal: Read and write the signed-in user's private dream journal.\n  pkce: S256\n  dynamic_client_registration: https://dreaminterpreter.ai/oauth/register\n  token_endpoint_auth_methods: [none]\n  protected_resource_metadata: https://dreaminterpreter.ai/.well-known/oauth-protected-resource\n  authorization_server_metadata: https://dreaminterpreter.ai/.well-known/oauth-authorization-server\n  revocation: 'Docs: \"You can disconnect it any time by signing out of all devices on your account page.\"'\n  evidence: https://dreaminterpreter.ai/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/dreaminterpreter-ai/authentication/dreaminterpreter-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Dream Interpretation
- Dream Dictionary
- Consumer Apps
- MCP
- Lifestyle
---
