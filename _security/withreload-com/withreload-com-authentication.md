---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Reload Authentication
name_suffix: Authentication
oauth_flows: []
overview: Reload declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Reload
provider_slug: withreload-com
scheme_count: 4
schemes:
- access_token_lifetime: 5 minutes
  bearer: 'Authorization: Bearer <token>'
  description: Streamable HTTP MCP server with OAuth; clients register themselves (dynamic client registration) and the person signs in and approves in a browser. Protected resource metadata at https://mcp.firedrill.run/.well-known/oauth-protected-resource names authorization server https://signin.firedrill.run.
  name: mcp-oauth
  surface: https://mcp.firedrill.run
  token_endpoint: https://signin.firedrill.run/oauth2/token
  type: oauth2
- description: 'For agents without a browser: register with the person''s email at https://signin.firedrill.run/agent/identity using service_auth, give the person a claim verification_uri, complete the claim with the short code they read back, then exchange the identity assertion at /oauth2/token with resource=https://mcp.firedrill.run. Exact requests documented at https://signin.firedrill.run/agent/auth.md (not called).'
  flow: token-exchange (identity assertion)
  name: agent-identity-claim
  type: oauth2
- description: Workspace API key created under Settings -> API keys (or firedrill keys create) with a chosen expiry; shown once; acts as the creating user in that workspace; used by the CLI in CI.
  env_var: FIREDRILL_API_KEY
  in: env
  name: workspace-api-key
  type: apiKey
- description: firedrill login opens a browser page with a pre-filled code; the person signs in and approves; session stored locally.
  name: cli-browser-login
  type: device-code
slug: withreload-com-authentication
source_filename: withreload-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://firedrill.run/auth.md\ndocs: https://firedrill.run/auth.md\nschemes:\n- name: mcp-oauth\n  type: oauth2\n  surface: https://mcp.firedrill.run\n  description: Streamable HTTP MCP server with OAuth; clients register themselves (dynamic client registration) and the person signs in and approves in a browser. Protected resource metadata at https://mcp.firedrill.run/.well-known/oauth-protected-resource names authorization server https://signin.firedrill.run.\n  token_endpoint: https://signin.firedrill.run/oauth2/token\n  access_token_lifetime: 5 minutes\n  bearer: 'Authorization: Bearer <token>'\n- name: agent-identity-claim\n  type: oauth2\n  flow: token-exchange (identity assertion)\n  description: 'For agents without a browser: register with the person''s email at https://signin.firedrill.run/agent/identity using service_auth, give the person a claim verification_uri, complete the claim with the short code they read back,\
  \ then exchange the identity assertion at /oauth2/token with resource=https://mcp.firedrill.run. Exact requests documented at https://signin.firedrill.run/agent/auth.md (not called).'\n- name: workspace-api-key\n  type: apiKey\n  in: env\n  env_var: FIREDRILL_API_KEY\n  description: Workspace API key created under Settings -> API keys (or firedrill keys create) with a chosen expiry; shown once; acts as the creating user in that workspace; used by the CLI in CI.\n- name: cli-browser-login\n  type: device-code\n  description: firedrill login opens a browser page with a pre-filled code; the person signs in and approves; session stored locally.\ndocs_more:\n- https://docs.firedrill.run/account/team\n- https://docs.firedrill.run/agents/setup\n"
source_yaml_url: https://artifacts.apis.io/withreload-com/authentication/withreload-com-authentication.yml
summary_line: 4 schemes
tags:
- Company
- AI Agents
- Testing
- Browser Automation
- MCP
- Developer Tools
- Quality Assurance
- CLI
---
