---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bannx-brands-api-openapi.yml
  format: yaml
  label: Bannx Brands API
  slug: bannx-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-brands-api-openapi.yml
- filename: bannx-content-api-openapi.yml
  format: yaml
  label: Bannx Content API
  slug: bannx-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-content-api-openapi.yml
- filename: bannx-creatives-api-openapi.yml
  format: yaml
  label: Bannx Creatives API
  slug: bannx-creatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-creatives-api-openapi.yml
- filename: bannx-integrations-api-openapi.yml
  format: yaml
  label: Bannx Integrations API
  slug: bannx-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-integrations-api-openapi.yml
- filename: bannx-templates-api-openapi.yml
  format: yaml
  label: Bannx Templates API
  slug: bannx-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-templates-api-openapi.yml
- filename: bannx-verified-documents-api-openapi.yml
  format: yaml
  label: Bannx Verified documents API
  slug: bannx-verified-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-verified-documents-api-openapi.yml
- filename: bannx-workflows-api-openapi.yml
  format: yaml
  label: Bannx Workflows API
  slug: bannx-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bannx/openapi/bannx-workflows-api-openapi.yml
auth_types: []
description: Authentication methods for Bannx API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Bannx Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bannx declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Bannx
provider_slug: bannx
scheme_count: 2
schemes:
- authorize_url: https://bannx.com/oauth/authorize
  evidence: 'bannx runs a standard OAuth 2.1 server. Everything a client needs is in the discovery documents:'
  flows:
  - authorization_code
  how_to_obtain: Dynamic client registration at /oauth/register or use a client metadata URL as client_id; then perform the authorization code flow with PKCE.
  name: OAuth
  scopes:
  - mcp:read
  - mcp:write
  - mcp:social
  - template.read
  - template.render
  - workflow.process
  - webhook.manage
  type: oauth2
- evidence: 'Send the token in the Authorization header as a Bearer token:'
  header: Authorization
  how_to_obtain: Create an API key under Settings → Space → Developers and copy the token.
  location: header
  name: API key
  type: apiKey
slug: bannx-authentication
source_filename: bannx-authentication.yml
source_heading: Authentication Profile
source_url: https://bannx.com/docs/authentication.md
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://bannx.com/docs/authentication.md\nsources:\n- https://bannx.com/docs/authentication.md\n- https://bannx.com/docs/authentication\n- https://bannx.com/docs/api/v1-credentials/get-public-credential\n- https://bannx.com/docs/api/v1-credentials/report-public-credential\ndescription: Authentication methods for Bannx API\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: 'bannx runs a standard OAuth 2.1 server. Everything a client needs is in the discovery documents:'\n  flows:\n  - authorization_code\n  authorize_url: https://bannx.com/oauth/authorize\n  scopes:\n  - mcp:read\n  - mcp:write\n  - mcp:social\n  - template.read\n  - template.render\n  - workflow.process\n  - webhook.manage\n  how_to_obtain: Dynamic client registration at /oauth/register or use a client metadata URL as client_id; then perform the authorization code\n    flow with PKCE.\n- type: apiKey\n  name:\
  \ API key\n  evidence: 'Send the token in the Authorization header as a Bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key under Settings → Space → Developers and copy the token.\ndocs: https://bannx.com/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/bannx/authentication/bannx-authentication.yml
summary_line: 2 schemes
tags:
- Creative Automation
- Design
- Rendering API
- Marketing Tools
- AI Integration
---
