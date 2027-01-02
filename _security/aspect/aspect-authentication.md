---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: aspect-api-keys-api-openapi.yml
  format: yaml
  label: Aspect API Keys API
  slug: aspect-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspect/openapi/aspect-api-keys-api-openapi.yml
- filename: aspect-assets-api-openapi.yml
  format: yaml
  label: Aspect Assets API
  slug: aspect-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspect/openapi/aspect-assets-api-openapi.yml
- filename: aspect-attachments-api-openapi.yml
  format: yaml
  label: Aspect Attachments API
  slug: aspect-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspect/openapi/aspect-attachments-api-openapi.yml
- filename: aspect-canvases-api-openapi.yml
  format: yaml
  label: Aspect Canvases API
  slug: aspect-canvases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspect/openapi/aspect-canvases-api-openapi.yml
- filename: aspect-collections-api-openapi.yml
  format: yaml
  label: Aspect Collections API
  slug: aspect-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspect/openapi/aspect-collections-api-openapi.yml
- filename: aspect-comments-api-openapi.yml
  format: yaml
  label: Aspect Comments API
  slug: aspect-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspect/openapi/aspect-comments-api-openapi.yml
- filename: aspect-directories-api-openapi.yml
  format: yaml
  label: Aspect Directories API
  slug: aspect-directories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspect/openapi/aspect-directories-api-openapi.yml
- filename: aspect-filesystem-items-api-openapi.yml
  format: yaml
  label: Aspect Filesystem Items API
  slug: aspect-filesystem-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspect/openapi/aspect-filesystem-items-api-openapi.yml
- filename: aspect-metadata-api-openapi.yml
  format: yaml
  label: Aspect Metadata API
  slug: aspect-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspect/openapi/aspect-metadata-api-openapi.yml
- filename: aspect-search-api-openapi.yml
  format: yaml
  label: Aspect Search API
  slug: aspect-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspect/openapi/aspect-search-api-openapi.yml
- filename: aspect-share-templates-api-openapi.yml
  format: yaml
  label: Aspect Share Templates API
  slug: aspect-share-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspect/openapi/aspect-share-templates-api-openapi.yml
- filename: aspect-shares-api-openapi.yml
  format: yaml
  label: Aspect Shares API
  slug: aspect-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspect/openapi/aspect-shares-api-openapi.yml
- filename: aspect-teams-api-openapi.yml
  format: yaml
  label: Aspect Teams API
  slug: aspect-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspect/openapi/aspect-teams-api-openapi.yml
- filename: aspect-transcription-api-openapi.yml
  format: yaml
  label: Aspect Transcription API
  slug: aspect-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspect/openapi/aspect-transcription-api-openapi.yml
- filename: aspect-users-api-openapi.yml
  format: yaml
  label: Aspect Users API
  slug: aspect-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspect/openapi/aspect-users-api-openapi.yml
- filename: aspect-watermarks-api-openapi.yml
  format: yaml
  label: Aspect Watermarks API
  slug: aspect-watermarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspect/openapi/aspect-watermarks-api-openapi.yml
- filename: aspect-workspaces-api-openapi.yml
  format: yaml
  label: Aspect Workspaces API
  slug: aspect-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspect/openapi/aspect-workspaces-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Aspect Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aspect secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Aspect
provider_slug: aspect
scheme_count: 1
schemes:
- description: Aspect API keys start with `sk_`. Send your key in the `Authorization` header - the `Bearer` prefix is accepted but optional.
  in: header
  key_management:
    api: POST /api-keys (create_api_key), GET /api-keys (list_api_keys, metadata only), DELETE /api-keys/{api_key_id} (delete_api_key) revokes.
    ui: Settings > API Keys in the Aspect web app (https://app.aspect.inc); the key value is shown only once at creation time.
  key_prefix: sk_
  name: ApiKeyAuth
  parameter: Authorization
  permissions_model: 'An API key acts as you: every request is checked against your own workspace and team permissions.'
  sources:
  - openapi/aspect-openapi.yml
  - https://aspect.inc/docs/api-reference/index.md
  type: apiKey
  verify_with: GET /users/me (get_current_user)
slug: aspect-authentication
source_filename: aspect-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://aspect.inc/docs/api-reference/index.md\ndocs: https://aspect.inc/docs/api-reference\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  key_prefix: sk_\n  description: \"Aspect API keys start with `sk_`. Send your key in the `Authorization` header - the `Bearer` prefix is accepted but optional.\"\n  verify_with: GET /users/me (get_current_user)\n  key_management:\n    ui: Settings > API Keys in the Aspect web app (https://app.aspect.inc); the key value is shown only once at creation time.\n    api: POST /api-keys (create_api_key), GET /api-keys (list_api_keys, metadata only), DELETE /api-keys/{api_key_id} (delete_api_key) revokes.\n  permissions_model: \"An API key acts as you: every request is checked against your own workspace and team permissions.\"\n  sources:\n  - openapi/aspect-openapi.yml\n  - https://aspect.inc/docs/api-reference/index.md\n\
  other_surfaces:\n- surface: MCP server (https://api.aspect.inc/mcp)\n  description: \"OAuth opens an Aspect sign-in flow and is the recommended option for clients that support it. For a client that accepts explicit headers, you can use an Aspect API key as an Authorization: Bearer token instead.\"\n  source: https://aspect.inc/docs/mcp/index.md\n- surface: Aspect CLI\n  description: Credential sources reported by `aspect auth status --json` are desktop, env (ASPECT_API_KEY) or auth-file (~/.aspect/cli/auth.json, overridable with ASPECT_AUTH_FILE). A signed-in desktop session takes precedence over both an environment API key and a stored key. `auth login` validates and stores an API key; it is not a browser sign-in flow.\n  source: https://aspect.inc/docs/cli/authentication.md\nnote: The REST OpenAPI declares no oauth2 scheme and the docs publish no OAuth scope list, so no scopes artifact is written.\n"
source_yaml_url: https://artifacts.apis.io/aspect/authentication/aspect-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Artificial Intelligence
- Generative AI
- Creative Tools
- Video
- Media
- Collaboration
- Y Combinator
---
