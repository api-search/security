---
anonymous_access: false
api_key_in: []
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Energent.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Energent.ai secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Energent.ai
provider_slug: energent-ai
scheme_count: 1
schemes:
- access_token_lifetime: 1 hour
  applies_to:
  - https://mcp.energent.ai/mcp
  authorization_server: https://users.api.energent.ai
  authorization_server_source: OAuth protected-resource metadata of https://mcp.energent.ai/mcp (recorded in apis.yml by the discovery pass)
  client_registration: client-id-metadata-document (CIMD); dynamic client registration not supported
  connection_lifetime: up to 90 days
  description: 'Docs: "OAuth 2.1 with PKCE. Clients identify themselves with an OAuth client ID metadata document (CIMD). Dynamic client registration is not supported. Scopes: audit (required) and offline_access. Access tokens last 1 hour and refresh automatically. A connection lasts up to 90 days."'
  flow: authorization_code
  name: energent-mcp-oauth
  pkce: required
  revocation: 'Docs: "To disconnect an app, sign in to app.energent.ai and open Settings > Connected apps. The app loses access within 1 minute."'
  scopes:
  - audit
  - offline_access
  type: oauth2
slug: energent-ai-authentication
source_filename: energent-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://www.energent.ai/en/docs/mcp\ndocs: https://www.energent.ai/en/docs/mcp\nsummary:\n  types: [oauth2]\n  note: Energent publishes no REST API contract; the only documented programmatic surface is the remote MCP server at https://mcp.energent.ai/mcp, and this profile describes its sign-in as documented.\nschemes:\n- name: energent-mcp-oauth\n  type: oauth2\n  flow: authorization_code\n  pkce: required\n  description: 'Docs: \"OAuth 2.1 with PKCE. Clients identify themselves with an OAuth client ID metadata document (CIMD). Dynamic client registration is not supported. Scopes: audit (required) and offline_access. Access tokens last 1 hour and refresh automatically. A connection lasts up to 90 days.\"'\n  client_registration: client-id-metadata-document (CIMD); dynamic client registration not supported\n  authorization_server: https://users.api.energent.ai\n  authorization_server_source: OAuth protected-resource metadata\
  \ of https://mcp.energent.ai/mcp (recorded in apis.yml by the discovery pass)\n  scopes: [audit, offline_access]\n  access_token_lifetime: 1 hour\n  connection_lifetime: up to 90 days\n  revocation: 'Docs: \"To disconnect an app, sign in to app.energent.ai and open Settings > Connected apps. The app loses access within 1 minute.\"'\n  applies_to: [https://mcp.energent.ai/mcp]\n"
source_yaml_url: https://artifacts.apis.io/energent-ai/authentication/energent-ai-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Data Analysis
- Document Extraction
- Quality Control
- Spreadsheets
- MCP
---
