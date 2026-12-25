---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stardrift-mcp-server-api-openapi.yml
  format: yaml
  label: Stardrift MCP Server API
  slug: stardrift-mcp-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stardrift/openapi/stardrift-mcp-server-api-openapi.yml
- filename: stardrift-saved-api-openapi.yml
  format: yaml
  label: Stardrift Saved API
  slug: stardrift-saved-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stardrift/openapi/stardrift-saved-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Stardrift Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stardrift declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Stardrift
provider_slug: stardrift
scheme_count: 2
schemes:
- authorization_server_metadata: https://stardrift.ai/api/oauth/.well-known/oauth-authorization-server
  bearer_methods_supported:
  - header
  client_id_metadata_document_supported: true
  description: '"OAuth 2.1 with PKCE; dynamic client registration and client ID metadata documents are both supported" (docs). "Clients that cannot run an OAuth flow are not supported yet."'
  dynamic_client_registration: true
  flows:
    authorizationCode:
      authorizationUrl: https://stardrift.ai/oauth/authorize
      pkce: S256
  grant_types_supported:
  - authorization_code
  - refresh_token
  issuer: https://stardrift.ai/api/oauth
  name: Stardrift OAuth 2.1
  protected_resource_metadata: https://stardrift.ai/.well-known/oauth-protected-resource
  scopes:
  - guides:read
  - guides:write
  - bookings:read
  - saved:read
  - saved:write
  token_endpoint_auth_methods_supported:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
  unauthenticated_response: An unauthenticated request returns 401 with a WWW-Authenticate header that names the resource metadata URL and the scopes to request.
- description: The authorization server metadata advertises id_token signing, a jwks_uri and openid/profile/email/phone scopes.
  issuer: https://stardrift.ai/api/oauth
  type: openIdConnect
slug: stardrift-authentication
source_filename: stardrift-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.stardrift.ai/clients/other\ndocs: https://docs.stardrift.ai/clients/other\nnote: The saved OpenAPI (docs.stardrift.ai/openapi.json) declares no securitySchemes; the auth profile below is read from the docs and the provider's published OAuth discovery documents (GET only).\nschemes:\n- type: oauth2\n  name: Stardrift OAuth 2.1\n  description: '\"OAuth 2.1 with PKCE; dynamic client registration and client ID metadata documents are both supported\" (docs). \"Clients that cannot run an OAuth flow are not supported yet.\"'\n  flows:\n    authorizationCode:\n      authorizationUrl: https://stardrift.ai/oauth/authorize\n      pkce: S256\n  issuer: https://stardrift.ai/api/oauth\n  authorization_server_metadata: https://stardrift.ai/api/oauth/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://stardrift.ai/.well-known/oauth-protected-resource\n  grant_types_supported: [authorization_code, refresh_token]\n\
  \  token_endpoint_auth_methods_supported: [client_secret_basic, client_secret_post, none]\n  dynamic_client_registration: true\n  client_id_metadata_document_supported: true\n  bearer_methods_supported: [header]\n  scopes: [guides:read, guides:write, bookings:read, saved:read, saved:write]\n  unauthenticated_response: 'An unauthenticated request returns 401 with a WWW-Authenticate header that names the resource metadata URL and the scopes to request.'\n- type: openIdConnect\n  description: The authorization server metadata advertises id_token signing, a jwks_uri and openid/profile/email/phone scopes.\n  issuer: https://stardrift.ai/api/oauth\nprobes:\n- url: https://stardrift.ai/.well-known/oauth-protected-resource\n  status: 200\n- url: https://stardrift.ai/api/oauth/.well-known/oauth-authorization-server\n  status: 200\n"
source_yaml_url: https://artifacts.apis.io/stardrift/authentication/stardrift-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Travel
- Trip Planning
- Artificial Intelligence
- Itineraries
- MCP
- Model Context Protocol
---
