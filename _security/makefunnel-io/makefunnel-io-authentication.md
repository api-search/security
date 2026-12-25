---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: MakeFunnel Authentication
name_suffix: Authentication
oauth_flows: []
overview: MakeFunnel declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: MakeFunnel
provider_slug: makefunnel-io
scheme_count: 2
schemes:
- applies_to: https://app.makefunnel.io/mcp
  authorization_url: https://app.makefunnel.io/oauth/authorize
  docs_quote: Anmeldung per OAuth mit dynamischer Client-Registrierung, alternativ Zugangstoken
  dynamic_client_registration: true
  evidence: https://app.makefunnel.io/.well-known/oauth-authorization-server
  flow: authorizationCode
  name: oauth2
  pkce: S256
  registration_url: https://app.makefunnel.io/oauth/register
  scopes:
  - mcp
  token_endpoint_auth_methods:
  - none
  token_url: https://app.makefunnel.io/oauth/token
  type: oauth2
- description: Access token created in the MakeFunnel app under Integrations ("Integrationen") and sent as a Bearer token; also accepted by the raw-HTML endpoint /mcp/html/{project}/{page}.
  docs_quote: Alternativ erzeugst du in MakeFunnel unter Integrationen einen Zugangstoken und sendest ihn als Bearer-Token.
  name: accessToken
  scheme: bearer
  type: http
slug: makefunnel-io-authentication
source_filename: makefunnel-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.makefunnel.io/mcp-server-landingpage\ndocs: https://www.makefunnel.io/mcp-server-landingpage\nnote: No OpenAPI is published; the profile below is read from the MCP docs page, llms.txt and the OAuth discovery documents (fetched with GET, HTTP 200). No auth or token endpoint was called.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  dynamic_client_registration: true\n  authorization_url: https://app.makefunnel.io/oauth/authorize\n  token_url: https://app.makefunnel.io/oauth/token\n  registration_url: https://app.makefunnel.io/oauth/register\n  token_endpoint_auth_methods: [none]\n  scopes: [mcp]\n  applies_to: https://app.makefunnel.io/mcp\n  evidence: https://app.makefunnel.io/.well-known/oauth-authorization-server\n  docs_quote: \"Anmeldung per OAuth mit dynamischer Client-Registrierung, alternativ Zugangstoken\"\n- name: accessToken\n  type: http\n  scheme: bearer\n  description:\
  \ Access token created in the MakeFunnel app under Integrations (\"Integrationen\") and sent as a Bearer token; also accepted by the raw-HTML endpoint /mcp/html/{project}/{page}.\n  docs_quote: \"Alternativ erzeugst du in MakeFunnel unter Integrationen einen Zugangstoken und sendest ihn als Bearer-Token.\"\ndiscovery:\n  oauth_protected_resource: https://app.makefunnel.io/.well-known/oauth-protected-resource\n  oauth_authorization_server: https://app.makefunnel.io/.well-known/oauth-authorization-server\n  bearer_methods_supported: [header]\n"
source_yaml_url: https://artifacts.apis.io/makefunnel-io/authentication/makefunnel-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Funnel Builder
- Landing Pages
- Marketing
- CRM
- A/B Testing
- Webhooks
- MCP
- Artificial Intelligence
---
