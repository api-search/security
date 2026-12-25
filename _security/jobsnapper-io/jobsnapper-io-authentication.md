---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: JobSnapper Authentication
name_suffix: Authentication
oauth_flows: []
overview: JobSnapper declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: JobSnapper
provider_slug: jobsnapper-io
scheme_count: 2
schemes:
- acts_as: A key acts as the person who made it, with their role, in the company you made it in.
  format: 'Authorization: Bearer jsk_your_key_here'
  header: Authorization
  issuance: Profile > AI assistants and API keys > Make a key. The key is shown only once.
  key_prefix: jsk_
  name: bearerApiKey
  plans: Keys work on every plan and during the trial.
  revocation: Revoke on Profile, under AI assistants and API keys. Removing someone from your company turns off their keys there.
  scheme: bearer
  surface: REST API (https://jobsnapper.io/api/v1) and MCP fallback
  type: http
  who_can_issue: Owners, managers and media managers. Crew can't make keys.
- description: The assistant opens the JobSnapper page, where you sign in and press Allow. It gets its own access, which you can revoke on your Profile. The docs do not publish OAuth endpoints or scopes.
  docs: https://jobsnapper.io/docs/ai-assistants
  name: mcpOAuth
  surface: MCP server https://jobsnapper.io/mcp
  type: oauth2
slug: jobsnapper-io-authentication
source_filename: jobsnapper-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://jobsnapper.io/docs/api\n- https://jobsnapper.io/docs/ai-assistants\ndocs: https://jobsnapper.io/docs/api\nsummary: REST API calls send a personal API key as a Bearer token. The MCP server at https://jobsnapper.io/mcp uses an OAuth sign-in-and-Allow flow, or the same Bearer API key for tools that cannot sign in. No OpenAPI is published, so this profile is read from the docs only.\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  surface: REST API (https://jobsnapper.io/api/v1) and MCP fallback\n  header: Authorization\n  format: 'Authorization: Bearer jsk_your_key_here'\n  key_prefix: jsk_\n  issuance: Profile > AI assistants and API keys > Make a key. The key is shown only once.\n  who_can_issue: Owners, managers and media managers. Crew can't make keys.\n  acts_as: A key acts as the person who made it, with their role, in the company you made it in.\n  revocation: Revoke on Profile, under AI assistants\
  \ and API keys. Removing someone from your company turns off their keys there.\n  plans: Keys work on every plan and during the trial.\n- name: mcpOAuth\n  type: oauth2\n  surface: MCP server https://jobsnapper.io/mcp\n  description: The assistant opens the JobSnapper page, where you sign in and press Allow. It gets its own access, which you can revoke on your Profile. The docs do not publish OAuth endpoints or scopes.\n  docs: https://jobsnapper.io/docs/ai-assistants\n"
source_yaml_url: https://artifacts.apis.io/jobsnapper-io/authentication/jobsnapper-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Construction
- Contractors
- Photo Management
- WhatsApp
- MCP
- Marketing
---
