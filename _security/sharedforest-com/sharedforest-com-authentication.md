---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sharedforest-com-ask-api-openapi.yml
  format: yaml
  label: Shared Forest Ask API
  slug: sharedforest-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-ask-api-openapi.yml
- filename: sharedforest-com-chunks-api-openapi.yml
  format: yaml
  label: Shared Forest Chunks API
  slug: sharedforest-com-chunks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-chunks-api-openapi.yml
- filename: sharedforest-com-forest-api-openapi.yml
  format: yaml
  label: Shared Forest Forest API
  slug: sharedforest-com-forest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-forest-api-openapi.yml
- filename: sharedforest-com-sponsorship-api-openapi.yml
  format: yaml
  label: Shared Forest Sponsorship API
  slug: sharedforest-com-sponsorship-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-sponsorship-api-openapi.yml
- filename: sharedforest-com-visit-api-openapi.yml
  format: yaml
  label: Shared Forest Visit API
  slug: sharedforest-com-visit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-visit-api-openapi.yml
- filename: sharedforest-com-world-api-openapi.yml
  format: yaml
  label: Shared Forest World API
  slug: sharedforest-com-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-world-api-openapi.yml
auth_types: []
description: OAuth 2.1 authorization code flow with PKCE
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Shared Forest Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shared Forest declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Shared Forest
provider_slug: sharedforest-com
scheme_count: 2
schemes:
- authorize_url: https://sharedforest.com/oauth/authorize
  evidence: Use the OAuth 2.1 authorization code flow with PKCE (`code_challenge_method=S256` only; `plain` is rejected, and PKCE is required for every client).
  flows:
  - authorization_code
  how_to_obtain: Register the client via Dynamic Client Registration at https://sharedforest.com/oauth/register, then send the user to the authorization endpoint with required parameters (response_type=code, client_id, redirect_uri, scope, state, code_challenge, code_challenge_method=S256, resource).
  name: OAuth 2.1 authorization code
  scopes:
  - forest:read
  - sponsor:write
  - account:read
  type: oauth2
- evidence: 'Send `Authorization: Bearer <access_token>` on every POST to `https://sharedforest.com/mcp`.'
  header: Authorization
  how_to_obtain: Obtain the access token via the OAuth 2.1 authorization code flow (exchange the authorization code at the token endpoint).
  location: header
  name: Bearer token
  token_url: https://sharedforest.com/oauth/token
  type: http-bearer
slug: sharedforest-com-authentication
source_filename: sharedforest-com-authentication.yml
source_heading: Authentication Profile
source_url: https://sharedforest.com/.well-known/oauth-protected-resource/mcp
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sharedforest.com/.well-known/oauth-protected-resource/mcp\nsources:\n- https://sharedforest.com/.well-known/oauth-protected-resource/mcp\n- https://sharedforest.com/.well-known/oauth-authorization-server\n- https://sharedforest.com/auth.md\n- https://sharedforest.com/developers/agent-instructions.md\ndescription: OAuth 2.1 authorization code flow with PKCE\nschemes:\n- type: oauth2\n  name: OAuth 2.1 authorization code\n  evidence: Use the OAuth 2.1 authorization code flow with PKCE (`code_challenge_method=S256` only; `plain` is rejected, and PKCE is required\n    for every client).\n  flows:\n  - authorization_code\n  authorize_url: https://sharedforest.com/oauth/authorize\n  scopes:\n  - forest:read\n  - sponsor:write\n  - account:read\n  how_to_obtain: Register the client via Dynamic Client Registration at https://sharedforest.com/oauth/register, then send the user to\
  \ the authorization\n    endpoint with required parameters (response_type=code, client_id, redirect_uri, scope, state, code_challenge, code_challenge_method=S256,\n    resource).\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Send `Authorization: Bearer <access_token>` on every POST to `https://sharedforest.com/mcp`.'\n  location: header\n  header: Authorization\n  token_url: https://sharedforest.com/oauth/token\n  how_to_obtain: Obtain the access token via the OAuth 2.1 authorization code flow (exchange the authorization code at the token endpoint).\ndocs: https://sharedforest.com/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/sharedforest-com/authentication/sharedforest-com-authentication.yml
summary_line: 2 schemes
tags:
- Community
- Open Source
- Digital Forest
- Environmental
---
