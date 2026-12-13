---
anonymous_access: false
api_key_in: []
api_specs:
- filename: youspot-com-ask-api-openapi.yml
  format: yaml
  label: YouSpot Ask API
  slug: youspot-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youspot-com/openapi/youspot-com-ask-api-openapi.yml
- filename: youspot-com-commerce-api-openapi.yml
  format: yaml
  label: YouSpot Commerce API
  slug: youspot-com-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youspot-com/openapi/youspot-com-commerce-api-openapi.yml
- filename: youspot-com-directory-api-openapi.yml
  format: yaml
  label: YouSpot Directory API
  slug: youspot-com-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youspot-com/openapi/youspot-com-directory-api-openapi.yml
- filename: youspot-com-discovery-api-openapi.yml
  format: yaml
  label: YouSpot Discovery API
  slug: youspot-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youspot-com/openapi/youspot-com-discovery-api-openapi.yml
- filename: youspot-com-jobs-api-openapi.yml
  format: yaml
  label: YouSpot Jobs API
  slug: youspot-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youspot-com/openapi/youspot-com-jobs-api-openapi.yml
- filename: youspot-com-mcp-api-openapi.yml
  format: yaml
  label: YouSpot MCP API
  slug: youspot-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youspot-com/openapi/youspot-com-mcp-api-openapi.yml
- filename: youspot-com-oauth-api-openapi.yml
  format: yaml
  label: YouSpot OAuth API
  slug: youspot-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youspot-com/openapi/youspot-com-oauth-api-openapi.yml
auth_types: []
description: YouSpot API authentication
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: YouSpot Authentication
name_suffix: Authentication
oauth_flows: []
overview: YouSpot declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: YouSpot
provider_slug: youspot-com
scheme_count: 2
schemes:
- authorize_url: https://youspot.com/oauth/authorize
  evidence: 'Call `/mcp` with `Authorization: Bearer <access_token>`.'
  header: Authorization
  how_to_obtain: Dynamic client registration then user consent via OAuth authorization code flow with PKCE (S256).
  location: header
  name: Bearer
  scopes:
  - linkedin
  token_url: https://youspot.com/oauth/token
  type: http-bearer
- evidence: 'A member who wants to script against their own account without running an OAuth flow can mint a named token on the MCP tab at https://youspot.com/user/integrations/mcp. Send it the same way, as `Authorization: Bearer <token>`.'
  header: Authorization
  how_to_obtain: Member mints a named token on the MCP tab at https://youspot.com/user/integrations/mcp.
  location: header
  name: API token
  type: http-bearer
slug: youspot-com-authentication
source_filename: youspot-com-authentication.yml
source_heading: Authentication Profile
source_url: https://youspot.com/docs/authentication.md
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://youspot.com/docs/authentication.md\nsources:\n- https://youspot.com/docs/authentication.md\n- https://youspot.com/.well-known/oauth-authorization-server\n- https://youspot.com/.well-known/oauth-protected-resource\n- https://youspot.com/auth.md\ndescription: YouSpot API authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Call `/mcp` with `Authorization: Bearer <access_token>`.'\n  location: header\n  header: Authorization\n  token_url: https://youspot.com/oauth/token\n  authorize_url: https://youspot.com/oauth/authorize\n  scopes:\n  - linkedin\n  how_to_obtain: Dynamic client registration then user consent via OAuth authorization code flow with PKCE (S256).\n- type: http-bearer\n  name: API token\n  evidence: 'A member who wants to script against their own account without running an OAuth flow can mint a named token on the MCP tab at https://youspot.com/user/integrations/mcp.\n\
  \    Send it the same way, as `Authorization: Bearer <token>`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Member mints a named token on the MCP tab at https://youspot.com/user/integrations/mcp.\ndocs: https://youspot.com/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/youspot-com/authentication/youspot-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- CRM
- Personal
- Software-as-a-Service
- Startups
---
