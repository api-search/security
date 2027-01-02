---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AI Visibility Check Authentication
name_suffix: Authentication
oauth_flows: []
overview: AI Visibility Check declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AI Visibility Check
provider_slug: aivisibilitycheck-io
scheme_count: 2
schemes:
- applies_to:
  - https://aivisibilitycheck.io/mcp
  - https://aivisibilitycheck.io/api/v1
  authorization_endpoint: https://aivisibilitycheck.io/api/auth/oauth2/authorize
  bearer_methods:
  - header
  dpop: true
  flows:
  - authorization_code
  - client_credentials
  - refresh_token
  issuer: https://aivisibilitycheck.io/api/auth
  name: oauth2
  pkce: S256
  registration_endpoint: https://aivisibilitycheck.io/api/auth/oauth2/register
  token_endpoint: https://aivisibilitycheck.io/api/auth/oauth2/token
  type: oauth2
- id_token_signing_alg:
  - EdDSA
  issuer: https://aivisibilitycheck.io/api/auth
  jwks_uri: https://aivisibilitycheck.io/api/auth/jwks
  name: openIdConnect
  type: openIdConnect
slug: aivisibilitycheck-io-authentication
source_filename: aivisibilitycheck-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://aivisibilitycheck.io/.well-known/oauth-authorization-server\ndocs: https://github.com/thecyberspark/aivisibilitycheck-mcp/blob/HEAD/README.md\nsummary: The remote MCP server and the account API resource are protected by OAuth 2.1 (authorization code + PKCE S256, dynamic client registration, client ID metadata documents). No API keys are documented.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n  issuer: https://aivisibilitycheck.io/api/auth\n  authorization_endpoint: https://aivisibilitycheck.io/api/auth/oauth2/authorize\n  token_endpoint: https://aivisibilitycheck.io/api/auth/oauth2/token\n  registration_endpoint: https://aivisibilitycheck.io/api/auth/oauth2/register\n  pkce: S256\n  dpop: true\n  bearer_methods:\n  - header\n  applies_to:\n  - https://aivisibilitycheck.io/mcp\n  - https://aivisibilitycheck.io/api/v1\n- name: openIdConnect\n\
  \  type: openIdConnect\n  issuer: https://aivisibilitycheck.io/api/auth\n  jwks_uri: https://aivisibilitycheck.io/api/auth/jwks\n  id_token_signing_alg:\n  - EdDSA\n"
source_yaml_url: https://artifacts.apis.io/aivisibilitycheck-io/authentication/aivisibilitycheck-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Visibility
- SEO
- Generative Engine Optimization
- MCP
- Website Audit
- Marketing
---
