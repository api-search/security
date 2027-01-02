---
anonymous_access: false
api_key_in: []
api_specs:
- filename: constructable-openapi-generated.yml
  format: yaml
  label: Constructable API
  slug: constructable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/constructable/openapi/_ae-authored/constructable-openapi-generated.yml
auth_types: []
description: Authentication methods for Constructable API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Constructable Authentication
name_suffix: Authentication
oauth_flows: []
overview: Constructable declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Constructable
provider_slug: constructable
scheme_count: 3
schemes:
- authorize_url: https://api.constructable.ai/oauth/authorize
  evidence: GraphQL accepts a Bearer token from an organization API OAuth client or from sign-in.
  flows:
  - authorization_code
  - refresh_token
  header: Authorization
  how_to_obtain: Create a confidential API client in Organization Settings → API Access, then run the authorization code flow with PKCE against the authorization server, requesting the api scope.
  location: header
  name: Organization API OAuth
  scopes:
  - api
  type: http-bearer
- authorize_url: https://api.constructable.ai/oauth/authorize
  evidence: MCP clients should not collect passwords. They use OAuth 2.1 with PKCE on the same authorization server, with the mcp scope.
  flows:
  - authorization_code
  - refresh_token
  header: Authorization
  how_to_obtain: Run the authorization code flow with PKCE against the same authorization server, requesting the mcp scope. No client secret is required for public MCP clients.
  location: header
  name: MCP OAuth
  scopes:
  - mcp
  type: http-bearer
- evidence: Use a session whose membership_type is OrganizationMembership (or CompanyMembership when you are acting as a company user). That token sets the organization on the request.
  header: Authorization
  how_to_obtain: POST https://api.constructable.ai/api/users/sign_in with email and password (and OTP if required) to receive a session token, then include it as a Bearer token.
  location: header
  name: Session token
  type: http-bearer
slug: constructable-authentication
source_filename: constructable-authentication.yml
source_heading: Authentication Profile
source_url: https://constructable.ai/api-docs/authentication.md
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://constructable.ai/api-docs/authentication.md\nsources:\n- https://constructable.ai/api-docs/authentication.md\n- https://constructable.ai/help/project-setup.md\ndescription: Authentication methods for Constructable API\nschemes:\n- type: http-bearer\n  name: Organization API OAuth\n  evidence: GraphQL accepts a Bearer token from an organization API OAuth client or from sign-in.\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: https://api.constructable.ai/oauth/authorize\n  scopes:\n  - api\n  how_to_obtain: Create a confidential API client in Organization Settings → API Access, then run the authorization code flow with PKCE against\n    the authorization server, requesting the api scope.\n- type: http-bearer\n  name: MCP OAuth\n  evidence: MCP clients should not collect passwords. They use OAuth 2.1 with PKCE\
  \ on the same authorization server, with the mcp scope.\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: https://api.constructable.ai/oauth/authorize\n  scopes:\n  - mcp\n  how_to_obtain: Run the authorization code flow with PKCE against the same authorization server, requesting the mcp scope. No client secret is\n    required for public MCP clients.\n- type: http-bearer\n  name: Session token\n  evidence: Use a session whose membership_type is OrganizationMembership (or CompanyMembership when you are acting as a company user). That token\n    sets the organization on the request.\n  location: header\n  header: Authorization\n  how_to_obtain: POST https://api.constructable.ai/api/users/sign_in with email and password (and OTP if required) to receive a session token,\n    then include it as a Bearer token.\ndocs: https://constructable.ai/api-docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/constructable/authentication/constructable-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Construction
- Artificial Intelligence
- Project Management
- Software-as-a-Service
---
