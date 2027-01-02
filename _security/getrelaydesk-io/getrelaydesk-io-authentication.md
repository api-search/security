---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Relaydesk Authentication
name_suffix: Authentication
oauth_flows: []
overview: Relaydesk declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Relaydesk
provider_slug: getrelaydesk-io
scheme_count: 2
schemes:
- applies_to: https://app.getrelaydesk.io/mcp
  bearer_methods:
  - header
  dynamic_client_registration: https://app.getrelaydesk.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://app.getrelaydesk.io/oauth/authorize
      scopes:
        mcp: Access the Relaydesk MCP connector
      tokenUrl: https://app.getrelaydesk.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: relaydesk-oauth
  pkce: S256
  revocation_endpoint: https://app.getrelaydesk.io/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
- name: follow-up-boss-api-key
  note: The customer pastes their own Follow Up Boss API key (Admin -> API) into the Relaydesk workspace; "Relaydesk stores it encrypted and shows only the last four characters." It is not presented by the MCP client.
  role: upstream credential
  type: apiKey
slug: getrelaydesk-io-authentication
source_filename: getrelaydesk-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://app.getrelaydesk.io/.well-known/oauth-protected-resource\n- https://app.getrelaydesk.io/.well-known/oauth-authorization-server\n- https://getrelaydesk.io/docs\ndocs: https://getrelaydesk.io/docs\nname: Relaydesk authentication\nschemes:\n- name: relaydesk-oauth\n  type: oauth2\n  applies_to: https://app.getrelaydesk.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.getrelaydesk.io/oauth/authorize\n      tokenUrl: https://app.getrelaydesk.io/oauth/token\n      scopes:\n        mcp: Access the Relaydesk MCP connector\n  pkce: S256\n  dynamic_client_registration: https://app.getrelaydesk.io/oauth/register\n  revocation_endpoint: https://app.getrelaydesk.io/oauth/revoke\n  token_endpoint_auth_methods: [none]\n  grant_types: [authorization_code, refresh_token]\n  bearer_methods: [header]\n- name: follow-up-boss-api-key\n  type: apiKey\n  role: upstream credential\n  note: The customer pastes\
  \ their own Follow Up Boss API key (Admin -> API) into the Relaydesk workspace; \"Relaydesk stores it encrypted and shows only the last four characters.\" It is not presented by the MCP client.\nsummary: MCP clients authenticate with OAuth 2.1-style authorization code + PKCE against app.getrelaydesk.io (RFC 9728 protected-resource and RFC 8414 authorization-server metadata both served anonymously); a single scope, mcp.\n"
source_yaml_url: https://artifacts.apis.io/getrelaydesk-io/authentication/getrelaydesk-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- CRM
- Real Estate
- Follow Up Boss
- AI Connectors
---
