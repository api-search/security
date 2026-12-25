---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: LinkLane Authentication
name_suffix: Authentication
oauth_flows: []
overview: LinkLane declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: LinkLane
provider_slug: linklane
scheme_count: 2
schemes:
- description: Anonymous access for get_freight_quote, get_quote_by_id, about_linklane, list_services, get_company_info, request_callback (per tool _meta.securitySchemes in tools/list).
  name: noauth
  source: json-schema/linklane-mcp-tools-list.json
  type: none
- authorization_response_iss_parameter_supported: true
  authorization_server_metadata: https://mcp.linklane.ai/.well-known/oauth-authorization-server
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.linklane.ai/oauth/authorize
      refreshUrl: https://mcp.linklane.ai/oauth/token
      scopes:
        account:read: Claims, standing orders, saved docks, team, spend
        account:write: Change standing orders, saved docks, invite teammates
        bookings:write: Prepare and confirm bookings
        quotes:read: Quotes at the connected account's own prices
        shipments:read: Shipments, tracking and documents
      tokenUrl: https://mcp.linklane.ai/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://mcp.linklane.ai
  jwks_uri: https://mcp.linklane.ai/.well-known/jwks.json
  name: oauth2
  note: Endpoints read from the published RFC 8414 / RFC 9728 metadata (GET, HTTP 200, 2026-12-23); none of the oauth endpoints were called.
  pkce: S256
  protected_resource_metadata: https://mcp.linklane.ai/.well-known/oauth-protected-resource
  registration_endpoint: https://mcp.linklane.ai/oauth/register
  revocation_endpoint: https://mcp.linklane.ai/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: linklane-authentication
source_filename: linklane-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://mcp.linklane.ai/.well-known/oauth-protected-resource\ndocs: https://linklane.ai/ai\nsummary: >-\n  LinkLane exposes no public REST API; its programmatic surface is the remote MCP connector at\n  https://mcp.linklane.ai/mcp. Tools for quotes and company facts are anonymous (per-tool\n  securitySchemes `noauth`); account tools require OAuth 2.0 authorization code with PKCE (S256),\n  bearer token in the Authorization header. Public clients (token_endpoint_auth_methods_supported:\n  none), dynamic client registration and client ID metadata documents are advertised. Docs: \"To see\n  your shipments or book, Claude asks you to sign in to LinkLane the first time and to allow access.\"\n  Disconnecting: \"Remove LinkLane in your assistant's connector or app settings. That revokes its\n  access to your LinkLane account.\"\nschemes:\n- name: noauth\n  type: none\n  description: Anonymous access for get_freight_quote, get_quote_by_id,\
  \ about_linklane, list_services, get_company_info, request_callback (per tool _meta.securitySchemes in tools/list).\n  source: json-schema/linklane-mcp-tools-list.json\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.linklane.ai/oauth/authorize\n      tokenUrl: https://mcp.linklane.ai/oauth/token\n      refreshUrl: https://mcp.linklane.ai/oauth/token\n      scopes:\n        quotes:read: Quotes at the connected account's own prices\n        shipments:read: Shipments, tracking and documents\n        bookings:write: Prepare and confirm bookings\n        account:read: Claims, standing orders, saved docks, team, spend\n        account:write: Change standing orders, saved docks, invite teammates\n  pkce: S256\n  grant_types: [authorization_code, refresh_token]\n  bearer_methods: [header]\n  token_endpoint_auth_methods: [none]\n  registration_endpoint: https://mcp.linklane.ai/oauth/register\n  revocation_endpoint: https://mcp.linklane.ai/oauth/revoke\n\
  \  jwks_uri: https://mcp.linklane.ai/.well-known/jwks.json\n  issuer: https://mcp.linklane.ai\n  client_id_metadata_document_supported: true\n  authorization_response_iss_parameter_supported: true\n  protected_resource_metadata: https://mcp.linklane.ai/.well-known/oauth-protected-resource\n  authorization_server_metadata: https://mcp.linklane.ai/.well-known/oauth-authorization-server\n  note: Endpoints read from the published RFC 8414 / RFC 9728 metadata (GET, HTTP 200, 2026-12-23); none of the oauth endpoints were called.\n"
source_yaml_url: https://artifacts.apis.io/linklane/authentication/linklane-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Freight
- Freight Brokerage
- Logistics
- Shipping
- Trucking
- Artificial Intelligence
- MCP
---
