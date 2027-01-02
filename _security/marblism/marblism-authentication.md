---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Marblism Authentication
name_suffix: Authentication
oauth_flows: []
overview: Marblism declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Marblism
provider_slug: marblism
scheme_count: 1
schemes:
- authorization_response_iss_parameter_supported: true
  authorization_url: https://ai.marblism.com/api/mcp/oauth/authorize
  bearer_methods_supported:
  - header
  client_id_metadata_document_supported: true
  code_challenge_methods:
  - S256
  consent_model: 'Each person signing in picks the workspaces the connected app may reach;

    only workspace owners can connect an app.

    '
  dynamic_client_registration: true
  evidence:
  - https://ai.marblism.com/.well-known/oauth-protected-resource
  - https://ai.marblism.com/.well-known/oauth-authorization-server
  - https://help.marblism.com/en/articles/18974046-how-to-use-your-ai-employees-in-claude-chatgpt
  flow: authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://ai.marblism.com
  name: mcp-oauth2
  pkce_required: true
  registration_url: https://ai.marblism.com/api/mcp/oauth/register
  resource: https://ai.marblism.com/mcp
  response_types:
  - code
  revocation_url: https://ai.marblism.com/api/mcp/oauth/revoke
  scopes:
  - marblism
  token_endpoint_auth_methods:
  - none
  token_url: https://ai.marblism.com/api/mcp/oauth/token
  type: oauth2
slug: marblism-authentication
source_filename: marblism-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://help.marblism.com/en/articles/18974046-how-to-use-your-ai-employees-in-claude-chatgpt\ndocs: https://help.marblism.com/en/articles/18974046-how-to-use-your-ai-employees-in-claude-chatgpt\nname: Marblism authentication\nsummary: |\n  Marblism has no public REST API. The only authenticated developer surface is\n  Marblism's remote MCP connector at https://ai.marblism.com/mcp, which is reached\n  with OAuth 2.0 (Authorization Code with PKCE). The connector URL is shared by\n  every user and holds no secret; each person signs in to Marblism at connect\n  time and the connected app can only reach the AI Employees of the workspaces\n  the user ticks during consent. Marblism supports Dynamic Client Registration\n  (RFC 7591) so unregistered MCP clients can register themselves, and advertises\n  its authorization server via OAuth 2.0 Protected Resource Metadata (RFC 9728).\nschemes:\n- name: mcp-oauth2\n  type: oauth2\n  flow:\
  \ authorization_code\n  pkce_required: true\n  code_challenge_methods: ['S256']\n  token_endpoint_auth_methods: ['none']\n  grant_types: ['authorization_code', 'refresh_token']\n  response_types: ['code']\n  authorization_url: https://ai.marblism.com/api/mcp/oauth/authorize\n  token_url: https://ai.marblism.com/api/mcp/oauth/token\n  registration_url: https://ai.marblism.com/api/mcp/oauth/register\n  revocation_url: https://ai.marblism.com/api/mcp/oauth/revoke\n  resource: https://ai.marblism.com/mcp\n  issuer: https://ai.marblism.com\n  scopes:\n  - marblism\n  bearer_methods_supported: ['header']\n  dynamic_client_registration: true\n  client_id_metadata_document_supported: true\n  authorization_response_iss_parameter_supported: true\n  consent_model: |\n    Each person signing in picks the workspaces the connected app may reach;\n    only workspace owners can connect an app.\n  evidence:\n  - https://ai.marblism.com/.well-known/oauth-protected-resource\n  - https://ai.marblism.com/.well-known/oauth-authorization-server\n\
  \  - https://help.marblism.com/en/articles/18974046-how-to-use-your-ai-employees-in-claude-chatgpt\nnotes:\n- MCP server at https://ai.marblism.com/mcp responds with HTTP 401 Unauthorized\n  without a bearer token; this confirms the OAuth-gated flow.\n- https://help.marblism.com/en/articles/14826186-when-will-the-api-be-available\n  states that Marblism has no public REST API; outside the MCP connector, the\n  platform is used through the web app, mobile apps and its integrations.\n"
source_yaml_url: https://artifacts.apis.io/marblism/authentication/marblism-authentication.yml
summary_line: 1 scheme
tags:
- AI Employees
- AI Agents
- Automation
- Small Business
- Marketing
- Sales
- SEO
- Customer Service
- Workflow Automation
- Y Combinator
---
