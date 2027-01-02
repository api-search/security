---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Nevuno Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nevuno declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Nevuno
provider_slug: nevuno-io
scheme_count: 2
schemes:
- header: 'Authorization: Bearer <token>'
  lifetime: 90 dias a partir do último uso
  name: bearerToken
  revocation: Painel → Configurações → Tokens de API; nevuno logout revoga o token do computador
  scheme: bearer
  scopes:
  - Total
  - Leitura
  source: https://docs.nevuno.io/cli/tokens
  token_prefix: nvn_
  type: http
- description: Secret per-service deploy URL generated in the service settings; whoever holds it can deploy that one service. Can be regenerated or disabled.
  name: deployUrl
  source: https://docs.nevuno.io/app/deploy-pelo-ci
  type: capability-url
slug: nevuno-io-authentication
source_filename: nevuno-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.nevuno.io/cli/tokens\n- https://docs.nevuno.io/app/deploy-pelo-ci\ndocs: https://docs.nevuno.io/cli/tokens\nsummary: Bearer access tokens (prefix nvn_) issued by browser login from the CLI or MCP, with Total (read/write) or Leitura (read-only) access, valid 90 days from last use and revocable in the dashboard; plus per-service secret deploy URLs for CI.\nschemes:\n- name: bearerToken\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <token>'\n  token_prefix: nvn_\n  scopes:\n  - Total\n  - Leitura\n  lifetime: 90 dias a partir do último uso\n  revocation: Painel → Configurações → Tokens de API; nevuno logout revoga o token do computador\n  source: https://docs.nevuno.io/cli/tokens\n- name: deployUrl\n  type: capability-url\n  description: Secret per-service deploy URL generated in the service settings; whoever holds it can deploy that one service. Can be regenerated or disabled.\n  source: https://docs.nevuno.io/app/deploy-pelo-ci\n"
source_yaml_url: https://artifacts.apis.io/nevuno-io/authentication/nevuno-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Platform-as-a-Service
- Hosting
- Deployment
- Cloud
- Database
- Brazil
- MCP
- CLI
- Developer Tools
---
