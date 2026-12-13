---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: supovia-com-batch-api-openapi.yml
  format: yaml
  label: Supovia Batch API
  slug: supovia-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-batch-api-openapi.yml
- filename: supovia-com-conversations-api-openapi.yml
  format: yaml
  label: Supovia Conversations API
  slug: supovia-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-conversations-api-openapi.yml
- filename: supovia-com-customers-api-openapi.yml
  format: yaml
  label: Supovia Customers API
  slug: supovia-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-customers-api-openapi.yml
- filename: supovia-com-documents-api-openapi.yml
  format: yaml
  label: Supovia Documents API
  slug: supovia-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-documents-api-openapi.yml
- filename: supovia-com-messages-api-openapi.yml
  format: yaml
  label: Supovia Messages API
  slug: supovia-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-messages-api-openapi.yml
- filename: supovia-com-sandbox-api-openapi.yml
  format: yaml
  label: Supovia Sandbox API
  slug: supovia-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-sandbox-api-openapi.yml
- filename: supovia-com-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Supovia Webhook subscriptions API
  slug: supovia-com-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-webhook-subscriptions-api-openapi.yml
- filename: supovia-com-websites-api-openapi.yml
  format: yaml
  label: Supovia Websites API
  slug: supovia-com-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-websites-api-openapi.yml
auth_types:
- http
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Supovia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Supovia secures its APIs with http, apiKey, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Supovia
provider_slug: supovia-com
scheme_count: 3
schemes:
- description: 'HTTP Basic auth carrying only the API key secret: Authorization: Basic base64(<key secret>). The key secret is the complete Basic-auth credential; do not append a colon or username.'
  issuance: Self-serve; create a scoped API key from a website's settings in the Supovia dashboard after signing up at https://app.supovia.com/signup (no sales or approval step).
  name: apiKey
  scheme: basic
  scoped: true
  scopes_ref: scopes/supovia-com-scopes.yml
  sources:
  - openapi/supovia-com-openapi.yml
  - https://www.supovia.com/auth.md
  type: http
- description: 'Operator session token issued by the Supovia dashboard: Authorization: Token <access token>. The auth guide says a dashboard session is for a human operator; do not copy its token into an agent configuration.'
  in: header
  name: accessToken
  parameter: Authorization
  sources:
  - openapi/supovia-com-openapi.yml
  - https://www.supovia.com/auth.md
  type: apiKey
- applies_to: https://mcp.supovia.com/mcp (MCP server, not the REST API)
  authorization_server_metadata: https://api.authrice.com/.well-known/oauth-authorization-server
  description: MCP clients use OAuth dynamic client registration through Authrice when supported; the user signs in, reviews requested scopes and approves; the code is exchanged using PKCE S256.
  flows:
    authorizationCode:
      pkce: S256
      registrationUrl: https://api.authrice.com/api/oauth/register
      tokenUrl: https://api.authrice.com/api/oauth/token
  name: mcpOAuth
  protected_resource_metadata: https://mcp.supovia.com/.well-known/oauth-protected-resource
  scopes:
  - supovia:read
  - supovia:write
  sources:
  - https://www.supovia.com/auth.md
  type: oauth2
slug: supovia-com-authentication
source_filename: supovia-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://www.supovia.com/auth.md\ndocs: https://www.supovia.com/auth.md\nsummary:\n  types:\n  - http\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: http\n  scheme: basic\n  description: 'HTTP Basic auth carrying only the API key secret: Authorization: Basic base64(<key secret>). The key secret is the complete Basic-auth credential; do not append a colon or username.'\n  issuance: Self-serve; create a scoped API key from a website's settings in the Supovia dashboard after signing up at https://app.supovia.com/signup (no sales or approval step).\n  scoped: true\n  scopes_ref: scopes/supovia-com-scopes.yml\n  sources:\n  - openapi/supovia-com-openapi.yml\n  - https://www.supovia.com/auth.md\n- name: accessToken\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Operator session token issued by the Supovia dashboard: Authorization: Token <access token>. The auth guide\
  \ says a dashboard session is for a human operator; do not copy its token into an agent configuration.'\n  sources:\n  - openapi/supovia-com-openapi.yml\n  - https://www.supovia.com/auth.md\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://mcp.supovia.com/mcp (MCP server, not the REST API)\n  flows:\n    authorizationCode:\n      pkce: S256\n      tokenUrl: https://api.authrice.com/api/oauth/token\n      registrationUrl: https://api.authrice.com/api/oauth/register\n  authorization_server_metadata: https://api.authrice.com/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://mcp.supovia.com/.well-known/oauth-protected-resource\n  scopes:\n  - supovia:read\n  - supovia:write\n  description: MCP clients use OAuth dynamic client registration through Authrice when supported; the user signs in, reviews requested scopes and approves; the code is exchanged using PKCE S256.\n  sources:\n  - https://www.supovia.com/auth.md\nfailure_modes:\n- status: 401\n  meaning:\
  \ the credential is missing, expired, revoked, or invalid. Re-authenticate or create a replacement key.\n- status: 403\n  meaning: the credential is valid but lacks the requested scope or organization access. Request the narrow missing scope.\n- status: 429\n  meaning: the API-key quota is exhausted. Honor `Retry-After` and do not loop.\nrevocation: Delete an API key from the Supovia dashboard to revoke it immediately. Disconnect Supovia in the MCP host or account settings to revoke an OAuth grant.\n"
source_yaml_url: https://artifacts.apis.io/supovia-com/authentication/supovia-com-authentication.yml
summary_line: http/apiKey/oauth2 · 3 schemes
tags:
- Company
- Customer Service
- Live Chat
- Help Desk
- Shared Inbox
- AI Agents
- WhatsApp
- Webhook
- MCP
---
