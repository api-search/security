---
anonymous_access: false
api_key_in: []
api_specs:
- filename: the-context-company-openapi-generated.yml
  format: yaml
  label: The Context Company REST API
  slug: the-context-company-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-context-company/openapi/_ae-authored/the-context-company-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: The Context Company Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Context Company declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: The Context Company
provider_slug: the-context-company
scheme_count: 3
schemes:
- applies_to:
  - REST API https://api.thecontext.company/v1
  - MCP read tools
  description: 'Read-only API key created on the dashboard Access Data page, scoped Dev only, Prod only or Dev + Prod; passed as Authorization: Bearer <your-api-key>. Cannot ingest traces.'
  docs: https://www.thecontextcompany.com/docs/access-data/api
  key_prefix: tcc_key
  name: bearerApiKey
  scheme: bearer
  type: http
- description: Ingestion keys used to send traces from your AI application; managed in Settings by admins.
  docs: https://www.thecontextcompany.com/docs/access-data/api
  in: env TCC_API_KEY (SDK)
  key_prefix: tcc_prod
  name: ingestionKey
  type: apiKey
- applies_to:
  - MCP server https://api.thecontext.company/mcp
  authorization_server: https://auth.thecontextcompany.com
  description: Sign in with your Context Company account via OAuth for full MCP access; write tools require OAuth.
  docs: https://www.thecontextcompany.com/docs/access-data/mcp
  dynamic_client_registration: true
  flows:
  - authorization_code (PKCE S256)
  - device_code
  - refresh_token
  - token-exchange
  metadata: https://api.thecontext.company/.well-known/oauth-authorization-server
  name: oauth
  protected_resource_metadata: https://api.thecontext.company/.well-known/oauth-protected-resource
  type: oauth2
slug: the-context-company-authentication
source_filename: the-context-company-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: The Context Company authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://www.thecontextcompany.com/docs/access-data/api\ndocs: https://www.thecontextcompany.com/docs/access-data/api\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  applies_to:\n  - REST API https://api.thecontext.company/v1\n  - MCP read tools\n  key_prefix: tcc_key\n  description: 'Read-only API key created on the dashboard Access Data page, scoped Dev only, Prod only or Dev + Prod; passed as Authorization: Bearer <your-api-key>. Cannot ingest traces.'\n  docs: https://www.thecontextcompany.com/docs/access-data/api\n- name: ingestionKey\n  type: apiKey\n  in: env TCC_API_KEY (SDK)\n  key_prefix: tcc_prod\n  description: Ingestion keys used to send traces from your AI application; managed in Settings by admins.\n  docs: https://www.thecontextcompany.com/docs/access-data/api\n- name: oauth\n  type: oauth2\n  applies_to:\n  - MCP server https://api.thecontext.company/mcp\n\
  \  flows:\n  - authorization_code (PKCE S256)\n  - device_code\n  - refresh_token\n  - token-exchange\n  authorization_server: https://auth.thecontextcompany.com\n  metadata: https://api.thecontext.company/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://api.thecontext.company/.well-known/oauth-protected-resource\n  dynamic_client_registration: true\n  description: Sign in with your Context Company account via OAuth for full MCP access; write tools require OAuth.\n  docs: https://www.thecontextcompany.com/docs/access-data/mcp\n"
source_yaml_url: https://artifacts.apis.io/the-context-company/authentication/the-context-company-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- Observability
- LLM Observability
- Tracing
- Analytics
- MCP
- OpenTelemetry
- Developer Tools
---
