---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rippit-com-bulk-api-openapi.yml
  format: yaml
  label: Rippit Bulk API
  slug: rippit-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rippit-com/openapi/rippit-com-bulk-api-openapi.yml
- filename: rippit-com-bulk-export-api-openapi.yml
  format: yaml
  label: Rippit Bulk Export API
  slug: rippit-com-bulk-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rippit-com/openapi/rippit-com-bulk-export-api-openapi.yml
- filename: rippit-com-bulk-ingest-api-openapi.yml
  format: yaml
  label: Rippit Bulk Ingest API
  slug: rippit-com-bulk-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rippit-com/openapi/rippit-com-bulk-ingest-api-openapi.yml
auth_types: []
description: Authentication methods for Rippit as documented.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Rippit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rippit declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Rippit
provider_slug: rippit-com
scheme_count: 2
schemes:
- evidence: 'Send it as a bearer token:


    ```http theme={null}

    Authorization: Bearer <token>

    ```'
  header: Authorization
  how_to_obtain: 'Create one with `rippit token create`, or in Rippit chat: ask to "connect via API" and click **Create API token**. Only a workspace admin can create a token.'
  location: header
  name: API token
  type: http-bearer
- evidence: Authentication | OAuth, using dynamic client registration
  how_to_obtain: When adding Rippit as a custom MCP server in ChatGPT, the connection uses OAuth with dynamic client registration; no client secret is required.
  name: OAuth (dynamic client registration)
  type: oauth2
slug: rippit-com-authentication
source_filename: rippit-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.rippit.com/api-reference/authentication.md
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.rippit.com/api-reference/authentication.md\nsources:\n- https://docs.rippit.com/api-reference/authentication.md\n- https://docs.rippit.com/clients/claude/admin.md\n- https://docs.rippit.com/clients/claude/end-user.md\n- https://docs.rippit.com/clients/chatgpt/admin.md\ndescription: Authentication methods for Rippit as documented.\nschemes:\n- type: http-bearer\n  name: API token\n  evidence: 'Send it as a bearer token:\n\n\n    ```http theme={null}\n\n    Authorization: Bearer <token>\n\n    ```'\n  location: header\n  header: Authorization\n  how_to_obtain: 'Create one with `rippit token create`, or in Rippit chat: ask to \"connect via API\" and click **Create API token**. Only a workspace\n    admin can create a token.'\n- type: oauth2\n  name: OAuth (dynamic client registration)\n  evidence: Authentication | OAuth, using dynamic client registration\n  how_to_obtain:\
  \ When adding Rippit as a custom MCP server in ChatGPT, the connection uses OAuth with dynamic client registration; no client secret\n    is required.\ndocs: https://docs.rippit.com/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/rippit-com/authentication/rippit-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Data Platform
- Artificial Intelligence
- Growth Data
- Integration
- Analytics
---
