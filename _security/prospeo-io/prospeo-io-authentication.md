---
anonymous_access: false
api_key_in: []
api_specs:
- filename: prospeo-io-openapi-generated.yml
  format: yaml
  label: Prospeo REST API
  slug: prospeo-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospeo-io/openapi/_ae-authored/prospeo-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Prospeo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prospeo declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Prospeo
provider_slug: prospeo-io
scheme_count: 2
schemes:
- applies_to:
  - REST API https://api.prospeo.io
  - hosted MCP https://mcp.prospeo.io
  - local MCP (PROSPEO_API_KEY)
  docs: https://prospeo.io/api-docs/authentication
  header: X-KEY
  in: header
  name: apiKey
  obtain: app.prospeo.io → API Management; multiple keys allowed
  type: apiKey
- applies_to:
  - hosted MCP https://mcp.prospeo.io
  authorization_url: https://prod.prospeo.io/api/v2/oauth/authorize
  docs: https://prospeo.io/api-docs/mcp-authentication
  flows:
  - authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  manual_clients: app.prospeo.io → Integration → MCP → Manage OAuth Clients
  name: mcpOAuth
  pkce: S256
  registration_url: https://prod.prospeo.io/api/v2/oauth/register
  revocation_url: https://prod.prospeo.io/api/v2/oauth/revoke
  scopes:
  - mcp
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  - none
  token_url: https://prod.prospeo.io/api/v2/oauth/token
  type: oauth2
slug: prospeo-io-authentication
source_filename: prospeo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://prospeo.io/api-docs/authentication\n- https://prospeo.io/api-docs/mcp-authentication\n- https://mcp.prospeo.io/.well-known/oauth-authorization-server\ndocs: https://prospeo.io/api-docs/authentication\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: X-KEY\n  applies_to:\n  - REST API https://api.prospeo.io\n  - hosted MCP https://mcp.prospeo.io\n  - local MCP (PROSPEO_API_KEY)\n  obtain: app.prospeo.io → API Management; multiple keys allowed\n  docs: https://prospeo.io/api-docs/authentication\n- name: mcpOAuth\n  type: oauth2\n  applies_to:\n  - hosted MCP https://mcp.prospeo.io\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_url: https://prod.prospeo.io/api/v2/oauth/authorize\n  token_url: https://prod.prospeo.io/api/v2/oauth/token\n  registration_url: https://prod.prospeo.io/api/v2/oauth/register\n  revocation_url: https://prod.prospeo.io/api/v2/oauth/revoke\n  scopes:\n  - mcp\n\
  \  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - client_secret_post\n  - client_secret_basic\n  - none\n  manual_clients: app.prospeo.io → Integration → MCP → Manage OAuth Clients\n  docs: https://prospeo.io/api-docs/mcp-authentication\n"
source_yaml_url: https://artifacts.apis.io/prospeo-io/authentication/prospeo-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- B2B Data
- Data Enrichment
- Email Finder
- Lead Generation
- Sales Intelligence
- MCP
---
