---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Noloco Authentication
name_suffix: Authentication
oauth_flows: []
overview: Noloco declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Noloco
provider_slug: noloco
scheme_count: 2
schemes:
- evidence: https://guides.noloco.io/api-documentation/api-overview
  format: 'Authorization: Bearer <App API Key>'
  header: Authorization
  issuance: App API Key is revealed from the app's Settings > Integrations & API Keys page; a separate Account API Key with account-wide access is revealed from the Noloco dashboard Integrations page. Both keys are tied to the user account that reveals them; deactivating the user invalidates the keys.
  key_name: App API Key
  rotation: not documented
  scheme: bearer
  source: https://guides.noloco.io/settings/integrations-and-api-keys
  surface: Noloco App GraphQL API
  type: http
- authorization_server: https://api.core.noloco.io/oauth
  bearer_methods_supported:
  - header
  consent: 'Interactive browser consent: the first client call opens a Noloco consent screen that lets the signed-in user pick which apps the client can access and whether it receives read-only or read + write on each. Scope is chosen at sign-in and re-runnable to change either.'
  evidence: https://api.core.noloco.io/.well-known/oauth-protected-resource
  flows:
  - authorization_code
  resource: https://api.core.noloco.io/mcp
  resource_signing_alg_values_supported:
  - RS256
  revocation: Per-client OAuth tokens; revoking one does not affect others. Per-app role check runs on every call, so if the user loses data admin access to an app, the build tools stop working on that app with no new token needed.
  scheme: oauth2
  scopes:
  - mcp:read
  - mcp:write
  source: https://guides.noloco.io/settings/mcp-integration
  surface: Noloco MCP (Builder MCP and App MCP)
  type: oauth2
slug: noloco-authentication
source_filename: noloco-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://guides.noloco.io/api-documentation/api-overview\ndocs: https://guides.noloco.io/api-documentation/api-overview\nname: Noloco authentication\nsummary: >-\n  Noloco publishes two distinct authentication surfaces. The App GraphQL API\n  (https://api.portals.noloco.io/data/<app_name>) is authenticated with a\n  Bearer App API Key issued per Noloco app from Settings > Integrations & API\n  Keys. The MCP servers at https://api.core.noloco.io/mcp and\n  https://api.core.noloco.io/mcp/apps/<app-name> are authenticated with OAuth\n  2.0 against Noloco's own authorization server at\n  https://api.core.noloco.io/oauth, as advertised in the server's\n  oauth-protected-resource metadata; there is no long-lived MCP key.\nschemes:\n- scheme: bearer\n  surface: Noloco App GraphQL API\n  type: http\n  header: Authorization\n  format: 'Authorization: Bearer <App API Key>'\n  key_name: App API Key\n  issuance: >-\n    App API Key is revealed\
  \ from the app's Settings > Integrations & API Keys\n    page; a separate Account API Key with account-wide access is revealed from\n    the Noloco dashboard Integrations page. Both keys are tied to the user\n    account that reveals them; deactivating the user invalidates the keys.\n  rotation: not documented\n  evidence: https://guides.noloco.io/api-documentation/api-overview\n  source: https://guides.noloco.io/settings/integrations-and-api-keys\n- scheme: oauth2\n  surface: Noloco MCP (Builder MCP and App MCP)\n  type: oauth2\n  flows:\n  - authorization_code\n  authorization_server: https://api.core.noloco.io/oauth\n  resource: https://api.core.noloco.io/mcp\n  scopes:\n  - mcp:read\n  - mcp:write\n  bearer_methods_supported:\n  - header\n  resource_signing_alg_values_supported:\n  - RS256\n  consent: >-\n    Interactive browser consent: the first client call opens a Noloco consent\n    screen that lets the signed-in user pick which apps the client can access\n    and whether it receives\
  \ read-only or read + write on each. Scope is\n    chosen at sign-in and re-runnable to change either.\n  revocation: >-\n    Per-client OAuth tokens; revoking one does not affect others. Per-app role\n    check runs on every call, so if the user loses data admin access to an\n    app, the build tools stop working on that app with no new token needed.\n  evidence: https://api.core.noloco.io/.well-known/oauth-protected-resource\n  source: https://guides.noloco.io/settings/mcp-integration\nnotes:\n- The documentation states that GraphQL introspection is disabled on the\n  anonymous endpoint and that a full schema can only be retrieved with the\n  app's own API key through the in-app GraphiQL Explorer.\n- Zapier, Make and n8n integrations require both the App API Key and the\n  Account API Key to connect.\n"
source_yaml_url: https://artifacts.apis.io/noloco/authentication/noloco-authentication.yml
summary_line: 2 schemes
tags:
- Company
- No-Code
- Portal Builder
- Client Portal
- Internal Tools
- GraphQL API
- Workflow Automation
- MCP Server
- CRM
---
