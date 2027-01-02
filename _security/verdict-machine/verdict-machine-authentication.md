---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Verdict Machine Authentication
name_suffix: Authentication
oauth_flows: []
overview: Verdict Machine declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Verdict Machine
provider_slug: verdict-machine
scheme_count: 2
schemes:
- authorization_url: https://app.verdictmachine.com/api/identity/o/authorize
  evidence: https://app.verdictmachine.com/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  - refresh_token
  name: oauth2
  openIdConnect: https://app.verdictmachine.com/.well-known/openid-configuration
  pkce: S256
  registration_url: https://app.verdictmachine.com/api/identity/o/api/clients
  revocation_url: https://app.verdictmachine.com/api/identity/o/api/revoke
  scopes:
  - openid
  token_url: https://app.verdictmachine.com/api/identity/o/api/token
  type: oauth2
  used_by: MCP connections for AI assistants
- description: Organization-scoped API keys issued and managed by organization administrators for server-to-server integrations and automated workflows; revocable and rotatable immediately in platform settings. Header name and format are not published.
  evidence: https://verdictmachine.com/auth.md
  name: organization-api-key
  type: apiKey
  used_by: server-to-server integrations
slug: verdict-machine-authentication
source_filename: verdict-machine-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://verdictmachine.com/auth.md\ndocs: https://verdictmachine.com/auth.md\nsummary: Closed, organization-scoped platform. AI assistants connect over MCP with an interactive OAuth 2.0 consent flow bound to the member's organization and role; server-to-server integrations use organization-scoped API keys issued by organization administrators. No anonymous access, public sandbox keys or self-serve registration.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_url: https://app.verdictmachine.com/api/identity/o/authorize\n  token_url: https://app.verdictmachine.com/api/identity/o/api/token\n  revocation_url: https://app.verdictmachine.com/api/identity/o/api/revoke\n  registration_url: https://app.verdictmachine.com/api/identity/o/api/clients\n  pkce: S256\n  scopes:\n  - openid\n  openIdConnect: https://app.verdictmachine.com/.well-known/openid-configuration\n  used_by:\
  \ MCP connections for AI assistants\n  evidence: https://app.verdictmachine.com/.well-known/oauth-authorization-server\n- name: organization-api-key\n  type: apiKey\n  description: Organization-scoped API keys issued and managed by organization administrators for server-to-server integrations and automated workflows; revocable and rotatable immediately in platform settings. Header name and format are not published.\n  used_by: server-to-server integrations\n  evidence: https://verdictmachine.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/verdict-machine/authentication/verdict-machine-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cybersecurity
- Digital Assets
- Blockchain Security
- Risk Management
- Cryptocurrency
- Transaction Monitoring
- MCP
- Fintech
- Artificial Intelligence
---
