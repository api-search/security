---
anonymous_access: false
api_key_in: []
api_specs:
- filename: clude-io-openapi-generated.yml
  format: yaml
  label: Clude API
  slug: clude-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clude-io/openapi/_ae-authored/clude-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Clude Authentication
name_suffix: Authentication
oauth_flows: []
overview: Clude declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Clude
provider_slug: clude-io
scheme_count: 2
schemes:
- applies_to: every hosted REST endpoint under https://clude.io/api/cortex except /register, and the remote MCP connector https://clude.io/api/mcp
  description: 'Docs: "Auth: `Authorization: Bearer <api_key>` on every endpoint except `/register`." The key is a `clk_...` value shown once at registration ("Save this API key — it will not be shown again."). SDK/MCP read it from the CORTEX_API_KEY env var.'
  format: 'Authorization: Bearer <api_key>'
  header: Authorization
  in: header
  key_prefix: clk_
  name: bearerAuth
  provisioning: 'Self-service, "no account, no email required": `npx @clude/sdk register` or POST https://clude.io/api/cortex/register with {"name": ...}; optional wallet (Solana address) or email for dashboard login. "Registration is rate-limited per IP." (Not called by this pipeline.)'
  scheme: bearer
  type: http
- description: CHANGELOG 3.2.0 (2026-05-18) states the remote MCP connector added `/.well-known/oauth-protected-resource` (RFC 9728) and `/.well-known/oauth-authorization-server` (RFC 8414) "so Claude's MCP client probe succeeds today and the upgrade to delegat[ed auth]" can follow; documented connector auth remains the Bearer API key. Not probed by this module.
  name: oauth-discovery
  source: https://raw.githubusercontent.com/sebbsssss/clude/HEAD/CHANGELOG.md
  status: discovery-only
  type: oauth2
slug: clude-io-authentication
source_filename: clude-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://clude.io/llms-full.txt\ndocs: https://clude.io/llms-full.txt\nname: Clude authentication\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <api_key>'\n  key_prefix: clk_\n  applies_to: every hosted REST endpoint under https://clude.io/api/cortex except /register, and the remote MCP connector https://clude.io/api/mcp\n  description: 'Docs: \"Auth: `Authorization: Bearer <api_key>` on every endpoint except `/register`.\" The key is a `clk_...` value shown once at registration (\"Save this API key — it will not be shown again.\"). SDK/MCP read it from the CORTEX_API_KEY env var.'\n  provisioning: 'Self-service, \"no account, no email required\": `npx @clude/sdk register` or POST https://clude.io/api/cortex/register with {\"name\": ...}; optional wallet (Solana address) or email for dashboard login. \"Registration is rate-limited per IP.\"\
  \ (Not called by this pipeline.)'\n- name: oauth-discovery\n  type: oauth2\n  status: discovery-only\n  description: CHANGELOG 3.2.0 (2026-05-18) states the remote MCP connector added `/.well-known/oauth-protected-resource` (RFC 9728) and `/.well-known/oauth-authorization-server` (RFC 8414) \"so Claude's MCP client probe succeeds today and the upgrade to delegat[ed auth]\" can follow; documented connector auth remains the Bearer API key. Not probed by this module.\n  source: https://raw.githubusercontent.com/sebbsssss/clude/HEAD/CHANGELOG.md\nnon_interactive: true\nenv_vars: [CORTEX_API_KEY, CLUDE_SETUP_EMAIL, SUPABASE_URL, SUPABASE_SERVICE_KEY, CLUDE_LOCAL]\n"
source_yaml_url: https://artifacts.apis.io/clude-io/authentication/clude-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Agent Memory
- Model Context Protocol
- Retrieval
- Knowledge Graph
- Open Source
---
