---
anonymous_access: false
api_key_in: []
api_specs:
- filename: realyield-co-uk-data-api-openapi.yml
  format: yaml
  label: RealYield Data API
  slug: realyield-co-uk-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realyield-co-uk/openapi/realyield-co-uk-data-api-openapi.yml
- filename: realyield-co-uk-mcp-api-openapi.yml
  format: yaml
  label: RealYield MCP API
  slug: realyield-co-uk-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realyield-co-uk/openapi/realyield-co-uk-mcp-api-openapi.yml
auth_types: []
description: RealYield uses OAuth2 with bearer tokens.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RealYield Authentication
name_suffix: Authentication
oauth_flows: []
overview: RealYield declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: RealYield
provider_slug: realyield-co-uk
scheme_count: 1
schemes:
- authorize_url: https://clerk.realyield.co.uk/oauth/authorize
  evidence: 'Send `Authorization: Bearer <access token>` on requests to https://www.realyield.co.uk/mcp.'
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: Redirect the user to the authorize URL (`https://clerk.realyield.co.uk/oauth/authorize`) using the authorization code flow with PKCE S256, then exchange the code at the token URL (`https://clerk.realyield.co.uk/oauth/token`).
  location: header
  name: OAuth2
  scopes:
  - profile
  token_url: https://clerk.realyield.co.uk/oauth/token
  type: oauth2
slug: realyield-co-uk-authentication
source_filename: realyield-co-uk-authentication.yml
source_heading: Authentication Profile
source_url: https://www.realyield.co.uk/auth.md
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.realyield.co.uk/auth.md\nsources:\n- https://www.realyield.co.uk/auth.md\ndescription: RealYield uses OAuth2 with bearer tokens.\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: 'Send `Authorization: Bearer <access token>` on requests to https://www.realyield.co.uk/mcp.'\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  token_url: https://clerk.realyield.co.uk/oauth/token\n  authorize_url: https://clerk.realyield.co.uk/oauth/authorize\n  scopes:\n  - profile\n  how_to_obtain: Redirect the user to the authorize URL (`https://clerk.realyield.co.uk/oauth/authorize`) using the authorization code flow with\n    PKCE S256, then exchange the code at the token URL (`https://clerk.realyield.co.uk/oauth/token`).\ndocs: https://www.realyield.co.uk/auth.md\n"
source_yaml_url: https://artifacts.apis.io/realyield-co-uk/authentication/realyield-co-uk-authentication.yml
summary_line: 1 scheme
tags:
- Calculators
- Guides
- Templates
- UK Landlords
- Property Yield
- Tax Guidance
- Tenancy Documents
---
