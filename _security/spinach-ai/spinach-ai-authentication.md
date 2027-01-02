---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Spinach AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spinach AI declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Spinach AI
provider_slug: spinach-ai
scheme_count: 3
schemes:
- client_registration: 'Only approved redirect URLs: "Send support the tool''s OAuth redirect URL (also called its callback URL) and we''ll approve it." (https://help.spinach.ai/en/articles/18707425-get-your-spinach-meetings-into-your-own-tools-api-mcp-and-automations.md)'
  description: '"Spinach uses its own OAuth flow, so you do not need a Client ID or Client Secret." Authorization is per user; users revoke access from Settings > Integrations > Authorized Applications. "an authorized MCP connection now stays valid for 12 months (previously 30 days)".'
  name: mcp-oauth
  scopes: not documented
  surface: Spinach AI MCP Server (https://mcp.spinach.ai/mcp)
  type: oauth2
- description: '"You''ll be prompted to enter your API key and email address." Key from Settings > Developer > Display API key.'
  docs: https://help.spinach.ai/en/articles/9905914-zapier-integration.md
  name: zapier-api-key
  surface: Spinach AI Zapier app
  type: apiKey
- description: Access by request from Settings > Developer ("Request access"); the credential type is not publicly documented.
  docs: https://help.spinach.ai/en/articles/18707425-get-your-spinach-meetings-into-your-own-tools-api-mcp-and-automations.md
  name: developer-api
  surface: Developer API (Transcript & AI Summary API), Enterprise only
  type: unknown
slug: spinach-ai-authentication
source_filename: spinach-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://help.spinach.ai/en/articles/11030670-mcp-configuration.md\ndocs: https://help.spinach.ai/en/articles/11030670-mcp-configuration.md\nsummary: No OpenAPI or securitySchemes are published. The MCP server uses a per-user OAuth flow with an allowlist of approved client redirect URLs; the Zapier app uses an API key plus account email; the Enterprise Developer API is granted by request and its auth is not documented publicly.\nschemes:\n- name: mcp-oauth\n  type: oauth2\n  surface: Spinach AI MCP Server (https://mcp.spinach.ai/mcp)\n  description: '\"Spinach uses its own OAuth flow, so you do not need a Client ID or Client Secret.\" Authorization is per user; users revoke access from Settings > Integrations > Authorized Applications. \"an authorized MCP connection now stays valid for 12 months (previously 30 days)\".'\n  client_registration: 'Only approved redirect URLs: \"Send support the tool''s OAuth redirect URL (also\
  \ called its callback URL) and we''ll approve it.\" (https://help.spinach.ai/en/articles/18707425-get-your-spinach-meetings-into-your-own-tools-api-mcp-and-automations.md)'\n  scopes: not documented\n- name: zapier-api-key\n  type: apiKey\n  surface: Spinach AI Zapier app\n  description: '\"You''ll be prompted to enter your API key and email address.\" Key from Settings > Developer > Display API key.'\n  docs: https://help.spinach.ai/en/articles/9905914-zapier-integration.md\n- name: developer-api\n  type: unknown\n  surface: Developer API (Transcript & AI Summary API), Enterprise only\n  description: Access by request from Settings > Developer (\"Request access\"); the credential type is not publicly documented.\n  docs: https://help.spinach.ai/en/articles/18707425-get-your-spinach-meetings-into-your-own-tools-api-mcp-and-automations.md\n"
source_yaml_url: https://artifacts.apis.io/spinach-ai/authentication/spinach-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Meeting Assistant
- Meeting Notes
- Transcription
- Productivity
- MCP
- Collaboration
---
