---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trustline-app-account-api-openapi.yml
  format: yaml
  label: Trustline Account API
  slug: trustline-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustline-app/openapi/trustline-app-account-api-openapi.yml
- filename: trustline-app-documents-api-openapi.yml
  format: yaml
  label: Trustline Documents API
  slug: trustline-app-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustline-app/openapi/trustline-app-documents-api-openapi.yml
- filename: trustline-app-ops-api-openapi.yml
  format: yaml
  label: Trustline Ops API
  slug: trustline-app-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustline-app/openapi/trustline-app-ops-api-openapi.yml
- filename: trustline-app-sign-up-api-openapi.yml
  format: yaml
  label: Trustline Sign Up API
  slug: trustline-app-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustline-app/openapi/trustline-app-sign-up-api-openapi.yml
- filename: trustline-app-templates-api-openapi.yml
  format: yaml
  label: Trustline Templates API
  slug: trustline-app-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustline-app/openapi/trustline-app-templates-api-openapi.yml
- filename: trustline-app-webhooks-api-openapi.yml
  format: yaml
  label: Trustline Webhooks API
  slug: trustline-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustline-app/openapi/trustline-app-webhooks-api-openapi.yml
auth_types: []
description: Trustline supports OAuth 2.1 (authorization code with PKCE and dynamic client registration) and API‑key authentication via a Bearer token header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Trustline Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trustline declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Trustline
provider_slug: trustline-app
scheme_count: 2
schemes:
- authorize_url: https://trustline.app/oauth/authorize
  evidence: 'Auth OAuth 2.1 with dynamic client registration and PKCE, or an API key ( Authorization: Bearer tlk_... )'
  flows:
  - authorization_code
  how_to_obtain: Dynamic client registration at https://trustline.app/oauth/register and user consent via the authorization endpoint; PKCE is required.
  name: OAuth 2.1
  scopes:
  - tl:read
  - tl:create
  - tl:update
  - tl:send
  - tl:delete
  type: oauth2
- evidence: 'Auth OAuth 2.1 with dynamic client registration and PKCE, or an API key ( Authorization: Bearer tlk_... )'
  header: Authorization
  how_to_obtain: Generate an API key (tlk_…) from the Trustline dashboard under API & Agents.
  location: header
  name: API key
  type: apiKey
slug: trustline-app-authentication
source_filename: trustline-app-authentication.yml
source_heading: Authentication Profile
source_url: https://trustline.app/.well-known/oauth-protected-resource
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://trustline.app/.well-known/oauth-protected-resource\nsources:\n- https://trustline.app/.well-known/oauth-protected-resource\n- https://trustline.app/.well-known/oauth-authorization-server\n- https://trustline.app/docs/mcp\n- https://trustline.app/docs/claude-code\ndescription: Trustline supports OAuth 2.1 (authorization code with PKCE and dynamic client registration) and API‑key authentication via a Bearer\n  token header.\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: 'Auth OAuth 2.1 with dynamic client registration and PKCE, or an API key ( Authorization: Bearer tlk_... )'\n  flows:\n  - authorization_code\n  authorize_url: https://trustline.app/oauth/authorize\n  scopes:\n  - tl:read\n  - tl:create\n  - tl:update\n  - tl:send\n  - tl:delete\n  how_to_obtain: Dynamic client registration at https://trustline.app/oauth/register and user consent via the authorization\
  \ endpoint; PKCE is\n    required.\n- type: apiKey\n  name: API key\n  evidence: 'Auth OAuth 2.1 with dynamic client registration and PKCE, or an API key ( Authorization: Bearer tlk_... )'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key (tlk_…) from the Trustline dashboard under API & Agents.\ndocs: https://trustline.app/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/trustline-app/authentication/trustline-app-authentication.yml
summary_line: 2 schemes
tags:
- E-Signature
- AI Agents
- MCP
- REST API
- Digital Contracts
---
