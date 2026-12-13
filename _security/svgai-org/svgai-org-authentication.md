---
anonymous_access: false
api_key_in: []
api_specs:
- filename: svgai-org-account-api-openapi.yml
  format: yaml
  label: SVG AI Account API
  slug: svgai-org-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgai-org/openapi/svgai-org-account-api-openapi.yml
- filename: svgai-org-generation-api-openapi.yml
  format: yaml
  label: SVG AI Generation API
  slug: svgai-org-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgai-org/openapi/svgai-org-generation-api-openapi.yml
- filename: svgai-org-vectorization-api-openapi.yml
  format: yaml
  label: SVG AI Vectorization API
  slug: svgai-org-vectorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgai-org/openapi/svgai-org-vectorization-api-openapi.yml
auth_types: []
description: Authentication methods for SVG AI
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SVG AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: SVG AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SVG AI
provider_slug: svgai-org
scheme_count: 2
schemes:
- evidence: 'Send either of these request headers, replacing the placeholder with your own key:


    ```http

    Authorization: Bearer YOUR_API_KEY

    ```'
  header: Authorization
  how_to_obtain: Sign in to the API and MCP console (https://www.svgai.org/dashboard/api) to create a key. The full key is shown once, when created.
  location: header
  name: Authorization
  type: apiKey
- authorize_url: https://www.svgai.org/api/oauth/authorize
  evidence: The authorization-code flow uses PKCE with S256. The metadata advertises the `mcp` and `offline_access` scopes; the latter supports continuing access with refresh tokens.
  flows:
  - authorization_code
  how_to_obtain: Add https://www.svgai.org/api/mcp to an OAuth‑capable MCP client, then follow the browser sign‑in and consent flow as described in the MCP OAuth documentation.
  name: MCP OAuth
  scopes:
  - mcp
  - offline_access
  type: oauth2
slug: svgai-org-authentication
source_filename: svgai-org-authentication.yml
source_heading: Authentication Profile
source_url: https://www.svgai.org/auth.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.svgai.org/auth.md\nsources:\n- https://www.svgai.org/auth.md\n- https://www.svgai.org/.well-known/oauth-protected-resource\n- https://www.svgai.org/.well-known/oauth-authorization-server\ndescription: Authentication methods for SVG AI\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: 'Send either of these request headers, replacing the placeholder with your own key:\n\n\n    ```http\n\n    Authorization: Bearer YOUR_API_KEY\n\n    ```'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in to the API and MCP console (https://www.svgai.org/dashboard/api) to create a key. The full key is shown once, when created.\n- type: oauth2\n  name: MCP OAuth\n  evidence: The authorization-code flow uses PKCE with S256. The metadata advertises the `mcp` and `offline_access` scopes; the latter supports\n    continuing access with refresh tokens.\n  flows:\n\
  \  - authorization_code\n  authorize_url: https://www.svgai.org/api/oauth/authorize\n  scopes:\n  - mcp\n  - offline_access\n  how_to_obtain: Add https://www.svgai.org/api/mcp to an OAuth‑capable MCP client, then follow the browser sign‑in and consent flow as described\n    in the MCP OAuth documentation.\ndocs: https://www.svgai.org/auth.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/svgai-org/authentication/svgai-org-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- SVG
- Graphics
- Generator
---
