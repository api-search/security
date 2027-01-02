---
anonymous_access: false
api_key_in: []
api_specs:
- filename: taskade-com-agent-api-openapi.yml
  format: yaml
  label: Taskade Agent API
  slug: taskade-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-agent-api-openapi.yml
- filename: taskade-com-bundle-api-openapi.yml
  format: yaml
  label: Taskade Bundle API
  slug: taskade-com-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-bundle-api-openapi.yml
- filename: taskade-com-folder-api-openapi.yml
  format: yaml
  label: Taskade Folder API
  slug: taskade-com-folder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-folder-api-openapi.yml
- filename: taskade-com-me-api-openapi.yml
  format: yaml
  label: Taskade Me API
  slug: taskade-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-me-api-openapi.yml
- filename: taskade-com-media-api-openapi.yml
  format: yaml
  label: Taskade Media API
  slug: taskade-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-media-api-openapi.yml
- filename: taskade-com-project-api-openapi.yml
  format: yaml
  label: Taskade Project API
  slug: taskade-com-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-project-api-openapi.yml
- filename: taskade-com-task-api-openapi.yml
  format: yaml
  label: Taskade Task API
  slug: taskade-com-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-task-api-openapi.yml
- filename: taskade-com-workspace-api-openapi.yml
  format: yaml
  label: Taskade Workspace API
  slug: taskade-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-workspace-api-openapi.yml
- filename: taskade-com-action-api-openapi.yml
  format: yaml
  label: Taskade Action API (v2, Beta)
  slug: taskade-com-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-action-api-openapi.yml
auth_types: []
description: Taskade API supports authentication via personal access tokens (Bearer token) and OAuth 2.0 Authorization Code flow with PKCE.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Taskade Authentication
name_suffix: Authentication
oauth_flows: []
overview: Taskade declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Taskade
provider_slug: taskade-com
scheme_count: 1
schemes:
- authorize_url: https://www.taskade.com/oauth2/authorize
  evidence: Taskade supports the Authorization Code grant with PKCE (S256) , the recommended flow for both confidential and public clients.
  header: Authorization
  how_to_obtain: Register an application at https://taskade.com/settings/api → OAuth2 Applications, then use the Authorization Code flow with PKCE to obtain an access token.
  location: header
  name: OAuth 2.0 Authorization Code with PKCE
  scopes:
  - mcp
  token_url: https://www.taskade.com/oauth2/token
  type: oauth2
slug: taskade-com-authentication
source_filename: taskade-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.taskade.com/docs/getting-started/authentication
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.taskade.com/docs/getting-started/authentication\nsources:\n- https://www.taskade.com/docs/getting-started/authentication\n- https://www.taskade.com/.well-known/oauth-protected-resource/mcp\n- https://docs.taskade.com/developers/authentication\n- https://www.taskade.com/learn/genesis/genesis-auth\ndescription: Taskade API supports authentication via personal access tokens (Bearer token) and OAuth 2.0 Authorization Code flow with PKCE.\nschemes:\n- type: oauth2\n  name: OAuth 2.0 Authorization Code with PKCE\n  evidence: Taskade supports the Authorization Code grant with PKCE (S256) , the recommended flow for both confidential and public clients.\n  location: header\n  header: Authorization\n  token_url: https://www.taskade.com/oauth2/token\n  authorize_url: https://www.taskade.com/oauth2/authorize\n  scopes:\n  - mcp\n  how_to_obtain: Register an application at https://taskade.com/settings/api\
  \ → OAuth2 Applications, then use the Authorization Code flow with\n    PKCE to obtain an access token.\ndocs: https://www.taskade.com/docs/getting-started/authentication\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/taskade-com/authentication/taskade-com-authentication.yml
summary_line: 1 scheme
tags:
- Collaboration
- Artificial Intelligence
- Productivity
- Remote Work
- Low-Code
---
