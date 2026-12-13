---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rrmacademy-org-articles-api-openapi.yml
  format: yaml
  label: RRM Academy Articles API
  slug: rrmacademy-org-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-articles-api-openapi.yml
- filename: rrmacademy-org-ask-api-openapi.yml
  format: yaml
  label: RRM Academy Ask API
  slug: rrmacademy-org-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-ask-api-openapi.yml
- filename: rrmacademy-org-bulk-api-openapi.yml
  format: yaml
  label: RRM Academy Bulk API
  slug: rrmacademy-org-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-bulk-api-openapi.yml
- filename: rrmacademy-org-health-api-openapi.yml
  format: yaml
  label: RRM Academy Health API
  slug: rrmacademy-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-health-api-openapi.yml
- filename: rrmacademy-org-mcp-api-openapi.yml
  format: yaml
  label: RRM Academy MCP API
  slug: rrmacademy-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-mcp-api-openapi.yml
- filename: rrmacademy-org-mutations-api-openapi.yml
  format: yaml
  label: RRM Academy Mutations API
  slug: rrmacademy-org-mutations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-mutations-api-openapi.yml
auth_types: []
description: 'RRM Academy supports two authentication methods: a self‑service personal Bearer API key and a standard OAuth 2.0 Authorization Code flow with PKCE.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: RRM Academy Authentication
name_suffix: Authentication
oauth_flows: []
overview: RRM Academy declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: RRM Academy
provider_slug: rrmacademy-org
scheme_count: 2
schemes:
- evidence: 'Add `Authorization: Bearer YOUR_API_KEY` as an HTTP header.'
  header: Authorization
  how_to_obtain: Create a free RRM Academy account, go to /account/mcp-keys, click **Generate new key**, copy the displayed token.
  location: header
  name: Personal Bearer API key
  scopes:
  - mcp:read
  - mcp:invoke
  - library:read
  - faq:read
  type: http-bearer
- authorize_url: https://mcp.rrmacademy.org/oauth/authorize
  evidence: 'Step 2: Send the account holder to https://mcp.rrmacademy.org/oauth/authorize with response_type=code, client_id, redirect_uri, code_challenge and code_challenge_method=S256.'
  flows:
  - authorization_code
  how_to_obtain: Register the client via POST https://mcp.rrmacademy.org/oauth/register (RFC 7591 dynamic client registration, public clients only), then follow the authorization code flow described in the x‑auth‑flow metadata.
  name: OAuth 2.0 Authorization Code (PKCE)
  scopes:
  - public
  type: oauth2
slug: rrmacademy-org-authentication
source_filename: rrmacademy-org-authentication.yml
source_heading: Authentication Profile
source_url: https://rrmacademy.org/connect/auth/index.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rrmacademy.org/connect/auth/index.md\nsources:\n- https://rrmacademy.org/connect/auth/index.md\n- https://rrmacademy.org/.well-known/oauth-protected-resource\n- https://mcp.rrmacademy.org/.well-known/oauth-protected-resource\ndescription: 'RRM Academy supports two authentication methods: a self‑service personal Bearer API key and a standard OAuth 2.0 Authorization Code\n  flow with PKCE.'\nschemes:\n- type: http-bearer\n  name: Personal Bearer API key\n  evidence: 'Add `Authorization: Bearer YOUR_API_KEY` as an HTTP header.'\n  location: header\n  header: Authorization\n  scopes:\n  - mcp:read\n  - mcp:invoke\n  - library:read\n  - faq:read\n  how_to_obtain: Create a free RRM Academy account, go to /account/mcp-keys, click **Generate new key**, copy the displayed token.\n- type: oauth2\n  name: OAuth 2.0 Authorization Code (PKCE)\n  evidence: 'Step 2: Send the account holder\
  \ to https://mcp.rrmacademy.org/oauth/authorize with response_type=code, client_id, redirect_uri, code_challenge\n    and code_challenge_method=S256.'\n  flows:\n  - authorization_code\n  authorize_url: https://mcp.rrmacademy.org/oauth/authorize\n  scopes:\n  - public\n  how_to_obtain: Register the client via POST https://mcp.rrmacademy.org/oauth/register (RFC 7591 dynamic client registration, public clients\n    only), then follow the authorization code flow described in the x‑auth‑flow metadata.\nnote: OAuth flow details (token endpoint, revoke endpoint) are provided in the .well-known metadata but are not required for the catalog entry\n  beyond the authorize URL and scope.\ndocs: https://rrmacademy.org/connect/auth/index.md\n"
source_yaml_url: https://artifacts.apis.io/rrmacademy-org/authentication/rrmacademy-org-authentication.yml
summary_line: 2 schemes
tags:
- Education
- Health
- Reproductive Medicine
- Non-Profit
- Community
---
