---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Geenie Authentication
name_suffix: Authentication
oauth_flows: []
overview: Geenie declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Geenie
provider_slug: geenie-io
scheme_count: 2
schemes:
- applies_to: https://api.geenie.io/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  description: OAuth 2.0 authorization code flow with PKCE protecting the remote MCP server; bearer token in the Authorization header. Claude's OAuth client and dynamic client registration are both supported, per the connector docs.
  dynamic_client_registration: https://api.geenie.io/register
  flows:
    authorizationCode:
      authorizationUrl: https://api.geenie.io/oauth/authorize
      tokenUrl: https://api.geenie.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://api.geenie.io
  name: geenie-oauth2
  pkce: S256
  scopes_published: false
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  - none
  type: oauth2
- description: The older stdio client geenie-mcp-client takes an API key (example placeholder prefixed sk_live_) obtained from app.geenie.io/dashboard/settings, passed as a command-line argument.
  name: geenie-api-key-legacy
  source: https://www.npmjs.com/package/geenie-mcp-client
  type: apiKey
slug: geenie-io-authentication
source_filename: geenie-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://api.geenie.io/.well-known/oauth-authorization-server\n- https://api.geenie.io/.well-known/oauth-protected-resource\n- https://geenie.io/connector\ndocs: https://geenie.io/connector\nschemes:\n- name: geenie-oauth2\n  type: oauth2\n  description: OAuth 2.0 authorization code flow with PKCE protecting the remote MCP server; bearer token in the Authorization header. Claude's OAuth client and dynamic client registration are both supported, per the connector docs.\n  issuer: https://api.geenie.io\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.geenie.io/oauth/authorize\n      tokenUrl: https://api.geenie.io/oauth/token\n  grant_types: [authorization_code, refresh_token]\n  pkce: S256\n  token_endpoint_auth_methods: [client_secret_post, client_secret_basic, none]\n  dynamic_client_registration: https://api.geenie.io/register\n  client_id_metadata_document_supported: true\n  bearer_methods: [header]\n\
  \  scopes_published: false\n  applies_to: https://api.geenie.io/mcp\n- name: geenie-api-key-legacy\n  type: apiKey\n  description: The older stdio client geenie-mcp-client takes an API key (example placeholder prefixed sk_live_) obtained from app.geenie.io/dashboard/settings, passed as a command-line argument.\n  source: https://www.npmjs.com/package/geenie-mcp-client\nupstream_authorization:\n  note: Customers connect their Amazon Ads and Seller Central accounts to Geenie through Login with Amazon (LWA) OAuth; Geenie then calls Amazon's Advertising and Selling Partner APIs on their behalf.\n  source: https://geenie.io/\n"
source_yaml_url: https://artifacts.apis.io/geenie-io/authentication/geenie-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- Amazon
- Advertising
- E-Commerce
- Marketplace Sellers
- Artificial Intelligence
- Analytics
---
