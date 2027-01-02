---
anonymous_access: false
api_key_in: []
api_specs:
- filename: autoagencia-io-ad-reports-api-openapi.yml
  format: yaml
  label: AutoAgencia Ad reports API
  slug: autoagencia-io-ad-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-ad-reports-api-openapi.yml
- filename: autoagencia-io-ad-settings-api-openapi.yml
  format: yaml
  label: AutoAgencia Ad settings API
  slug: autoagencia-io-ad-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-ad-settings-api-openapi.yml
- filename: autoagencia-io-ai-assistants-api-openapi.yml
  format: yaml
  label: AutoAgencia AI assistants API
  slug: autoagencia-io-ai-assistants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-ai-assistants-api-openapi.yml
- filename: autoagencia-io-billing-api-openapi.yml
  format: yaml
  label: AutoAgencia Billing API
  slug: autoagencia-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-billing-api-openapi.yml
- filename: autoagencia-io-content-api-openapi.yml
  format: yaml
  label: AutoAgencia Content API
  slug: autoagencia-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-content-api-openapi.yml
- filename: autoagencia-io-conversations-api-openapi.yml
  format: yaml
  label: AutoAgencia Conversations API
  slug: autoagencia-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-conversations-api-openapi.yml
- filename: autoagencia-io-crm-api-openapi.yml
  format: yaml
  label: AutoAgencia CRM API
  slug: autoagencia-io-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-crm-api-openapi.yml
- filename: autoagencia-io-email-verification-api-openapi.yml
  format: yaml
  label: AutoAgencia Email verification API
  slug: autoagencia-io-email-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-email-verification-api-openapi.yml
- filename: autoagencia-io-growth-audience-api-openapi.yml
  format: yaml
  label: AutoAgencia Growth & audience API
  slug: autoagencia-io-growth-audience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-growth-audience-api-openapi.yml
- filename: autoagencia-io-inbox-api-openapi.yml
  format: yaml
  label: AutoAgencia Inbox API
  slug: autoagencia-io-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-inbox-api-openapi.yml
- filename: autoagencia-io-invoices-api-openapi.yml
  format: yaml
  label: AutoAgencia Invoices API
  slug: autoagencia-io-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-invoices-api-openapi.yml
- filename: autoagencia-io-meta-events-api-openapi.yml
  format: yaml
  label: AutoAgencia Meta events API
  slug: autoagencia-io-meta-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-meta-events-api-openapi.yml
- filename: autoagencia-io-sales-api-openapi.yml
  format: yaml
  label: AutoAgencia Sales API
  slug: autoagencia-io-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-sales-api-openapi.yml
- filename: autoagencia-io-support-api-openapi.yml
  format: yaml
  label: AutoAgencia Support API
  slug: autoagencia-io-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-support-api-openapi.yml
- filename: autoagencia-io-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: AutoAgencia Webhook subscriptions API
  slug: autoagencia-io-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-webhook-subscriptions-api-openapi.yml
- filename: autoagencia-io-workspace-api-openapi.yml
  format: yaml
  label: AutoAgencia Workspace API
  slug: autoagencia-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-workspace-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AutoAgencia Authentication
name_suffix: Authentication
oauth_flows: []
overview: AutoAgencia secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AutoAgencia
provider_slug: autoagencia-io
scheme_count: 2
schemes:
- description: 'An `aa_zap_…` key, created by an owner or admin in **Integrations** (https://autoagencia.io/app/integracoes), sent as `Authorization: Bearer <key>`. Each key carries permissions:


    `crm:read` · `crm:write` · `email:verify` · `meta:events` · `hub:read` · `hub:write` · `fiscal:read` · `fiscal:write` · `ads:read` · `pbx:call` · `omnitube:raio-x` · `inbox:read` · `inbox:write` · `ads:write` · `support:'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/autoagencia-io-openapi.yml
  type: http
- applies_to: https://autoagencia.io/api/public/mcp
  client_id_metadata_document_supported: true
  description: 'Documented in docs/mcp.md: the assistant discovers sign-in from the protected-resource and authorization-server metadata; the owner signs in, picks the workspace and the permissions. Not declared as a securityScheme in the OpenAPI, which documents only the aa_zap_ bearer key.'
  dynamic_client_registration: https://autoagencia.io/api/public/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://autoagencia.io/app/conectar-assistente
      tokenUrl: https://autoagencia.io/api/public/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2 (MCP sign-in)
  pkce:
  - S256
  sources:
  - https://autoagencia.io/.well-known/oauth-authorization-server
  - https://autoagencia.io/.well-known/oauth-protected-resource
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: autoagencia-io-authentication
source_filename: autoagencia-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/autoagencia-io-openapi.yml; https://autoagencia.io/.well-known/oauth-authorization-server; https://autoagencia.io/docs/mcp.md\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'An `aa_zap_…` key, created by an owner or admin in **Integrations** (https://autoagencia.io/app/integracoes), sent as `Authorization: Bearer <key>`. Each key carries permissions:\n\n\n    `crm:read` · `crm:write` · `email:verify` · `meta:events` · `hub:read` · `hub:write` · `fiscal:read` · `fiscal:write` · `ads:read` · `pbx:call` · `omnitube:raio-x` · `inbox:read` · `inbox:write` · `ads:write`\n    · `support:'\n  sources:\n  - openapi/autoagencia-io-openapi.yml\n- name: oauth2 (MCP sign-in)\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://autoagencia.io/app/conectar-assistente\n      tokenUrl: https://autoagencia.io/api/public/oauth/token\n  pkce:\n\
  \  - S256\n  dynamic_client_registration: https://autoagencia.io/api/public/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  grant_types:\n  - authorization_code\n  - refresh_token\n  client_id_metadata_document_supported: true\n  applies_to: https://autoagencia.io/api/public/mcp\n  description: 'Documented in docs/mcp.md: the assistant discovers sign-in from the protected-resource and authorization-server metadata; the owner signs in, picks the workspace and the permissions. Not\n    declared as a securityScheme in the OpenAPI, which documents only the aa_zap_ bearer key.'\n  sources:\n  - https://autoagencia.io/.well-known/oauth-authorization-server\n  - https://autoagencia.io/.well-known/oauth-protected-resource\ndocs: https://autoagencia.io/docs/mcp.md\n"
source_yaml_url: https://artifacts.apis.io/autoagencia-io/authentication/autoagencia-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Marketing Automation
- AI Agents
- CRM
- Advertising
- WhatsApp
- Invoicing
- Brazil
- MCP
- Software-as-a-Service
---
