---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tern Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tern declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Tern
provider_slug: usetern-ai
scheme_count: 2
schemes:
- authorization_endpoint: https://zpbfqfqipbddrqilccyz.supabase.co/auth/v1/oauth/authorize
  authorization_server: https://zpbfqfqipbddrqilccyz.supabase.co/auth/v1
  evidence: '"Select Connect. You are sent to the SurplusMap sign-in page." (usetern.ai/docs)'
  flows:
  - authorizationCode
  metadata: https://zpbfqfqipbddrqilccyz.supabase.co/.well-known/oauth-authorization-server/auth/v1
  name: SurplusMap OAuth
  protected_resource_metadata: https://tern-mcp-537572042041.europe-west4.run.app/.well-known/oauth-protected-resource/mcp
  registration_endpoint: https://zpbfqfqipbddrqilccyz.supabase.co/auth/v1/oauth/clients/register
  token_endpoint: https://zpbfqfqipbddrqilccyz.supabase.co/auth/v1/oauth/token
  type: oauth2
- evidence: '"Automated or server-to-server use can authenticate with a Tern API key instead of OAuth, sent as Authorization: Bearer <key> or X-API-Key." (usetern.ai/docs)'
  headers:
  - 'Authorization: Bearer <key>'
  - X-API-Key
  - Api-Key
  - X-Tern-API-Key
  in: header
  name: Tern API key
  note: Keys are issued per environment and per customer; there is no self-service signup (provider README).
  type: apiKey
slug: usetern-ai-authentication
source_filename: usetern-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://usetern.ai/docs\n- https://github.com/useternai/usetern-mcp\n- https://tern-mcp-537572042041.europe-west4.run.app/.well-known/oauth-protected-resource/mcp\ndocs: https://usetern.ai/docs\nsummary: The Tern MCP server accepts OAuth sign-in with a SurplusMap account (Supabase authorization server advertised\n  in RFC 9728 protected-resource metadata) or a Tern API key for automated / server-to-server use.\nschemes:\n- name: SurplusMap OAuth\n  type: oauth2\n  flows:\n  - authorizationCode\n  authorization_server: https://zpbfqfqipbddrqilccyz.supabase.co/auth/v1\n  authorization_endpoint: https://zpbfqfqipbddrqilccyz.supabase.co/auth/v1/oauth/authorize\n  token_endpoint: https://zpbfqfqipbddrqilccyz.supabase.co/auth/v1/oauth/token\n  registration_endpoint: https://zpbfqfqipbddrqilccyz.supabase.co/auth/v1/oauth/clients/register\n  metadata: https://zpbfqfqipbddrqilccyz.supabase.co/.well-known/oauth-authorization-server/auth/v1\n\
  \  protected_resource_metadata: https://tern-mcp-537572042041.europe-west4.run.app/.well-known/oauth-protected-resource/mcp\n  evidence: '\"Select Connect. You are sent to the SurplusMap sign-in page.\" (usetern.ai/docs)'\n- name: Tern API key\n  type: apiKey\n  in: header\n  headers:\n  - 'Authorization: Bearer <key>'\n  - X-API-Key\n  - Api-Key\n  - X-Tern-API-Key\n  evidence: '\"Automated or server-to-server use can authenticate with a Tern API key instead of OAuth, sent as Authorization:\n    Bearer <key> or X-API-Key.\" (usetern.ai/docs)'\n  note: Keys are issued per environment and per customer; there is no self-service signup (provider README).\nnote: The provider README (github.com/useternai/usetern-mcp) still says the server runs no authorization server;\n  the live 401 challenge and usetern.ai/docs both show OAuth is now offered.\n"
source_yaml_url: https://artifacts.apis.io/usetern-ai/authentication/usetern-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- EV Charging
- Electric Vehicles
- Infrastructure
- Analytics
- MCP
- Energy
- Geospatial
---
