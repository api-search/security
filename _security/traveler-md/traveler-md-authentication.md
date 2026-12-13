---
anonymous_access: false
api_key_in: []
api_specs:
- filename: traveler-md-discovery-api-openapi.yml
  format: yaml
  label: TravelAI Solutions Inc. Discovery API
  slug: traveler-md-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveler-md/openapi/traveler-md-discovery-api-openapi.yml
- filename: traveler-md-mcp-api-openapi.yml
  format: yaml
  label: TravelAI Solutions Inc. MCP API
  slug: traveler-md-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveler-md/openapi/traveler-md-mcp-api-openapi.yml
- filename: traveler-md-oauth-api-openapi.yml
  format: yaml
  label: TravelAI Solutions Inc. OAuth API
  slug: traveler-md-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveler-md/openapi/traveler-md-oauth-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TravelAI Solutions Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: TravelAI Solutions Inc. declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TravelAI Solutions Inc.
provider_slug: traveler-md
scheme_count: 1
schemes:
- authorize_url: https://connect.traveler.md/v1/oauth/authorize
  evidence: The Traveler.md MCP server uses OAuth 2.1 with PKCE ( S256 ).
  flows:
  - authorization_code
  how_to_obtain: Dynamic client registration at https://connect.traveler.md/v1/oauth/register; registration requires no authentication and the token endpoint accepts client_secret_post, client_secret_basic, or no client authentication for public clients using PKCE.
  name: OAuth 2.1 with PKCE
  scopes:
  - profile.read
  - profile.create
  - profile.update
  - trip.read
  - trip.create
  - trip.update
  - trip.list
  type: oauth2
slug: traveler-md-authentication
source_filename: traveler-md-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.traveler.md/mcp/authentication
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.traveler.md/mcp/authentication\nsources:\n- https://docs.traveler.md/mcp/authentication\n- https://docs.traveler.md/mcp/setup\n- https://docs.traveler.md/guides\ndescription: Authentication\nschemes:\n- type: oauth2\n  name: OAuth 2.1 with PKCE\n  evidence: The Traveler.md MCP server uses OAuth 2.1 with PKCE ( S256 ).\n  flows:\n  - authorization_code\n  authorize_url: https://connect.traveler.md/v1/oauth/authorize\n  scopes:\n  - profile.read\n  - profile.create\n  - profile.update\n  - trip.read\n  - trip.create\n  - trip.update\n  - trip.list\n  how_to_obtain: Dynamic client registration at https://connect.traveler.md/v1/oauth/register; registration requires no authentication and the\n    token endpoint accepts client_secret_post, client_secret_basic, or no client authentication for public clients using PKCE.\ndocs: https://docs.traveler.md/mcp/authentication\n"
source_yaml_url: https://artifacts.apis.io/traveler-md/authentication/traveler-md-authentication.yml
summary_line: 1 scheme
tags:
- Travel
- Artificial Intelligence
- Memory
- Platform
---
