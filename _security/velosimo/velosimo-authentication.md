---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Velosimo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Velosimo declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Velosimo
provider_slug: velosimo
scheme_count: 3
schemes:
- description: Connector tenant endpoints (https://connect.velosimo.io/app/{app name}/...) take an X-Tenant-Access-Key and an X-Tenant-Access-Token issued by Velosimo per environment. Docs show them sent as HTTP headers (Accela EMSE script builds headers X-Tenant-Access-Key and X-Tenant-Access-Token) and also as query parameters on callback URLs (e.g. ...?X-Tenant-Access-Key=[unique key value]&X-Tenant-Access-Token=[unique token value]).
  in:
  - header
  - query
  name: tenantAccessKeyToken
  parameters:
  - X-Tenant-Access-Key
  - X-Tenant-Access-Token
  source: https://docs.velosimo.io/docs/platform/connectors/accela-adobe-sign/accela-configuration
  type: apiKey
- description: 'Tyler Cashiering external-system setup: "set the Authentication Type to Basic ... enter the Endpoint Address URL, Access ID, and Access Password provided to you by Velosimo", plus the X-Tenant-Access-Key and X-Tenant-Access-Token settings. "Access Password and X-Tenant-Access-Token both take the access token."'
  name: externalSystemBasic
  scheme: basic
  source: https://docs.velosimo.io/docs/platform/connectors/accela-tyler-cashiering/configure
  type: http
- description: The Velosimo MCP is added to Claude as a custom connector using an MCP server URL and OAuth Client ID "provided by Velosimo"; OAuth Client Secret "Not needed". The authorization server at connect.velosimo.io publishes RFC 8414 metadata.
  flows:
    authorizationCode:
      authorizationUrl: https://connect.velosimo.io/oauth/authorize
      tokenUrl: https://connect.velosimo.io/oauth/token
  grant_types_supported:
  - authorization_code
  - refresh_token
  metadata_url: https://connect.velosimo.io/.well-known/oauth-authorization-server
  name: velosimoMcpOAuth
  pkce:
  - S256
  source: https://docs.velosimo.io/docs/platform/velosimo-mcp
  token_endpoint_auth_methods_supported:
  - client_secret_post
  - none
  type: oauth2
slug: velosimo-authentication
source_filename: velosimo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.velosimo.io/llms-full.txt\n- https://docs.velosimo.io/docs/platform/velosimo-mcp\n- https://connect.velosimo.io/.well-known/oauth-authorization-server\ndocs: https://docs.velosimo.io/docs/platform/connectors\nnote: Velosimo publishes no OpenAPI yet (the developer platform page lists \"API reference — The OpenAPI file for each connector and toolkit\" as Coming soon), so this profile is read from connector setup guides and the OAuth metadata document only. No auth endpoint was called.\nschemes:\n- name: tenantAccessKeyToken\n  type: apiKey\n  description: Connector tenant endpoints (https://connect.velosimo.io/app/{app name}/...) take an X-Tenant-Access-Key and an X-Tenant-Access-Token issued by Velosimo per environment. Docs show them sent as HTTP headers (Accela EMSE script builds headers X-Tenant-Access-Key and X-Tenant-Access-Token) and also as query parameters on callback URLs (e.g. ...?X-Tenant-Access-Key=[unique\
  \ key value]&X-Tenant-Access-Token=[unique token value]).\n  in: [header, query]\n  parameters: [X-Tenant-Access-Key, X-Tenant-Access-Token]\n  source: https://docs.velosimo.io/docs/platform/connectors/accela-adobe-sign/accela-configuration\n- name: externalSystemBasic\n  type: http\n  scheme: basic\n  description: 'Tyler Cashiering external-system setup: \"set the Authentication Type to Basic ... enter the Endpoint Address URL, Access ID, and Access Password provided to you by Velosimo\", plus the X-Tenant-Access-Key and X-Tenant-Access-Token settings. \"Access Password and X-Tenant-Access-Token both take the access token.\"'\n  source: https://docs.velosimo.io/docs/platform/connectors/accela-tyler-cashiering/configure\n- name: velosimoMcpOAuth\n  type: oauth2\n  description: The Velosimo MCP is added to Claude as a custom connector using an MCP server URL and OAuth Client ID \"provided by Velosimo\"; OAuth Client Secret \"Not needed\". The authorization server at connect.velosimo.io\
  \ publishes RFC 8414 metadata.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://connect.velosimo.io/oauth/authorize\n      tokenUrl: https://connect.velosimo.io/oauth/token\n  pkce: [S256]\n  grant_types_supported: [authorization_code, refresh_token]\n  token_endpoint_auth_methods_supported: [client_secret_post, none]\n  metadata_url: https://connect.velosimo.io/.well-known/oauth-authorization-server\n  source: https://docs.velosimo.io/docs/platform/velosimo-mcp\n"
source_yaml_url: https://artifacts.apis.io/velosimo/authentication/velosimo-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Government
- GovTech
- Integration
- iPaaS
- No-Code
- Low-Code
- Connectors
---
