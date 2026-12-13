---
anonymous_access: false
api_key_in: []
api_specs:
- filename: linear-app-openapi-generated.yml
  format: yaml
  label: Linear API
  slug: linear-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linear-app/openapi/_ae-authored/linear-app-openapi-generated.yml
auth_types: []
description: 'Linear uses OAuth 2.0 Bearer tokens. Clients obtain an access token via the OAuth authorization endpoint and token endpoint, then send the token in the `Authorization: Bearer <token>` header for API and file‑storage requests.'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Linear Authentication
name_suffix: Authentication
oauth_flows: []
overview: Linear declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Linear
provider_slug: linear-app
scheme_count: 1
schemes:
- authorize_url: https://linear.app/oauth/authorize
  evidence: You can pass the same access token and `authorization` header as you would when making requests to our GraphQL API when requesting files from storage.
  flows:
  - authorization_code
  - client_credentials
  header: Authorization
  how_to_obtain: Create an OAuth2 Application in Linear settings, then follow the OAuth 2.0 authorization code or client‑credentials flow to receive an access token.
  location: header
  name: OAuth2 Bearer
  scopes:
  - read
  - write
  - issues:create
  - comments:create
  - timeSchedule:write
  - admin
  - oauth:create
  - customer:read
  - customer:write
  - initiative:read
  - initiative:write
  - customView:read
  - app:mentionable
  - app:assignable
  type: http-bearer
slug: linear-app-authentication
source_filename: linear-app-authentication.yml
source_heading: Authentication Profile
source_url: https://linear.app/developers/oauth-2-0-authentication.md
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://linear.app/developers/oauth-2-0-authentication.md\nsources:\n- https://linear.app/developers/oauth-2-0-authentication.md\n- https://linear.app/developers/oauth-actor-authorization.md\n- https://linear.app/developers/oauth-app-manifests.md\n- https://linear.app/developers/file-storage-authentication.md\ndescription: 'Linear uses OAuth 2.0 Bearer tokens. Clients obtain an access token via the OAuth authorization endpoint and token endpoint, then\n  send the token in the `Authorization: Bearer <token>` header for API and file‑storage requests.'\nschemes:\n- type: http-bearer\n  name: OAuth2 Bearer\n  evidence: You can pass the same access token and `authorization` header as you would when making requests to our GraphQL API when requesting\n    files from storage.\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  - client_credentials\n  authorize_url:\
  \ https://linear.app/oauth/authorize\n  scopes:\n  - read\n  - write\n  - issues:create\n  - comments:create\n  - timeSchedule:write\n  - admin\n  - oauth:create\n  - customer:read\n  - customer:write\n  - initiative:read\n  - initiative:write\n  - customView:read\n  - app:mentionable\n  - app:assignable\n  how_to_obtain: Create an OAuth2 Application in Linear settings, then follow the OAuth 2.0 authorization code or client‑credentials flow to receive\n    an access token.\ndocs: https://linear.app/developers/oauth-2-0-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/linear-app/authentication/linear-app-authentication.yml
summary_line: 1 scheme
tags:
- Project Management
- Issue Tracking
- Productivity
- Software-as-a-Service
- GraphQL
- Developer Tools
- Agents
---
