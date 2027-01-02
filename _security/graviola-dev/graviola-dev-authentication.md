---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Graviola
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Graviola Authentication
name_suffix: Authentication
oauth_flows: []
overview: Graviola declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Graviola
provider_slug: graviola-dev
scheme_count: 2
schemes:
- evidence: 'Set GRAVIOLA_API_KEY privately in your environment. This request checks authentication, your plan and remaining allowances without spending credits. Copy curl --fail-with-body https://api.graviola.dev/api/v1/usage \ -H "Authorization: Bearer $GRAVIOLA_API_KEY"'
  header: Authorization
  how_to_obtain: Create an API key in the Graviola portal (data.graviola.dev → API → Create API key) and store it in a private environment variable.
  location: header
  name: Bearer
  type: http-bearer
- evidence: 'OAuth is the recommended way to connect an MCP client: sign in to your verified Graviola account, choose a workspace and grant the access the workflow needs.'
  how_to_obtain: Initiate the OAuth flow from the client (e.g., Claude Code, Claude Desktop, Codex) which opens a browser for Graviola sign‑in and workspace consent.
  name: OAuth
  type: oauth2
slug: graviola-dev-authentication
source_filename: graviola-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.graviola.dev/connect-your-ai/
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.graviola.dev/connect-your-ai/\nsources:\n- https://docs.graviola.dev/connect-your-ai/\n- https://docs.graviola.dev/connect-graviola-claude-code-mcp-oauth/\n- https://graviola.dev/blog/connect-graviola-claude-desktop-oauth\n- https://graviola.dev/docs/api\ndescription: Authentication methods for Graviola\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Set GRAVIOLA_API_KEY privately in your environment. This request checks authentication, your plan and remaining allowances without\n    spending credits. Copy curl --fail-with-body https://api.graviola.dev/api/v1/usage \\ -H \"Authorization: Bearer $GRAVIOLA_API_KEY\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Graviola portal (data.graviola.dev → API → Create API key) and store it in a private environment variable.\n- type: oauth2\n  name: OAuth\n  evidence: 'OAuth\
  \ is the recommended way to connect an MCP client: sign in to your verified Graviola account, choose a workspace and grant the\n    access the workflow needs.'\n  how_to_obtain: Initiate the OAuth flow from the client (e.g., Claude Code, Claude Desktop, Codex) which opens a browser for Graviola sign‑in\n    and workspace consent.\ndocs: https://docs.graviola.dev/connect-your-ai/\n"
source_yaml_url: https://artifacts.apis.io/graviola-dev/authentication/graviola-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Recruiting
- Search
- Outreach
---
