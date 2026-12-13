---
anonymous_access: false
api_key_in: []
api_specs:
- filename: uploads-sh-files-api-openapi.yml
  format: yaml
  label: uploads.sh Files API
  slug: uploads-sh-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-files-api-openapi.yml
- filename: uploads-sh-galleries-api-openapi.yml
  format: yaml
  label: uploads.sh Galleries API
  slug: uploads-sh-galleries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-galleries-api-openapi.yml
- filename: uploads-sh-github-api-openapi.yml
  format: yaml
  label: uploads.sh GitHub API
  slug: uploads-sh-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-github-api-openapi.yml
- filename: uploads-sh-live-links-api-openapi.yml
  format: yaml
  label: uploads.sh Live links API
  slug: uploads-sh-live-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-live-links-api-openapi.yml
- filename: uploads-sh-maintenance-api-openapi.yml
  format: yaml
  label: uploads.sh Maintenance API
  slug: uploads-sh-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-maintenance-api-openapi.yml
- filename: uploads-sh-public-api-openapi.yml
  format: yaml
  label: uploads.sh Public API
  slug: uploads-sh-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-public-api-openapi.yml
- filename: uploads-sh-review-api-openapi.yml
  format: yaml
  label: uploads.sh Review API
  slug: uploads-sh-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-review-api-openapi.yml
- filename: uploads-sh-usage-api-openapi.yml
  format: yaml
  label: uploads.sh Usage API
  slug: uploads-sh-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-usage-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: uploads.sh Authentication
name_suffix: Authentication
oauth_flows: []
overview: uploads.sh declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: uploads.sh
provider_slug: uploads-sh
scheme_count: 2
schemes:
- evidence: OAuth (recommended). Clients that support MCP authorization find the authorization server on their own.
  header: Authorization
  how_to_obtain: Clients obtain tokens via the uploads.sh OAuth 2.1 authorization server (https://uploads.sh) using device code, authorization code, or other supported grant types.
  location: header
  name: OAuth
  type: http-bearer
- evidence: 'Send the token in the Authorization header: Authorization: Bearer upk_…'
  header: Authorization
  how_to_obtain: Run `uploads login` which performs a device‑authorization flow and mints a workspace token (up_<workspace>_… or ups_<workspace>_…).
  location: header
  name: Workspace token
  scopes:
  - files:read
  - files:write
  - files:delete
  type: http-bearer
slug: uploads-sh-authentication
source_filename: uploads-sh-authentication.yml
source_heading: Authentication Profile
source_url: https://uploads.sh/docs/mcp
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://uploads.sh/docs/mcp\nsources:\n- https://uploads.sh/docs/mcp\n- https://uploads.sh/auth.md\n- https://uploads.sh/docs/api\nschemes:\n- type: http-bearer\n  name: OAuth\n  evidence: OAuth (recommended). Clients that support MCP authorization find the authorization server on their own.\n  location: header\n  header: Authorization\n  how_to_obtain: Clients obtain tokens via the uploads.sh OAuth 2.1 authorization server (https://uploads.sh) using device code, authorization\n    code, or other supported grant types.\n- type: http-bearer\n  name: Workspace token\n  evidence: 'Send the token in the Authorization header: Authorization: Bearer upk_…'\n  location: header\n  header: Authorization\n  scopes:\n  - files:read\n  - files:write\n  - files:delete\n  how_to_obtain: Run `uploads login` which performs a device‑authorization flow and mints a workspace token (up_<workspace>_…\
  \ or ups_<workspace>_…).\ndocs: https://uploads.sh/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/uploads-sh/authentication/uploads-sh-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Developer Tools
- CI
- Automation
- Screenshots
---
