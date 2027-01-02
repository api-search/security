---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tella-account-api-openapi.yml
  format: yaml
  label: Tella Account API
  slug: tella-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-account-api-openapi.yml
- filename: tella-agent-chats-api-openapi.yml
  format: yaml
  label: Tella Agent chats API
  slug: tella-agent-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-agent-chats-api-openapi.yml
- filename: tella-analytics-api-openapi.yml
  format: yaml
  label: Tella Analytics API
  slug: tella-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-analytics-api-openapi.yml
- filename: tella-auto-capture-api-openapi.yml
  format: yaml
  label: Tella Auto Capture API
  slug: tella-auto-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-auto-capture-api-openapi.yml
- filename: tella-backgrounds-api-openapi.yml
  format: yaml
  label: Tella Backgrounds API
  slug: tella-backgrounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-backgrounds-api-openapi.yml
- filename: tella-clips-api-openapi.yml
  format: yaml
  label: Tella Clips API
  slug: tella-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-clips-api-openapi.yml
- filename: tella-credit-usage-api-openapi.yml
  format: yaml
  label: Tella Credit usage API
  slug: tella-credit-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-credit-usage-api-openapi.yml
- filename: tella-invoices-api-openapi.yml
  format: yaml
  label: Tella Invoices API
  slug: tella-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-invoices-api-openapi.yml
- filename: tella-library-api-openapi.yml
  format: yaml
  label: Tella Library API
  slug: tella-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-library-api-openapi.yml
- filename: tella-playlist-groups-api-openapi.yml
  format: yaml
  label: Tella Playlist Groups API
  slug: tella-playlist-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-playlist-groups-api-openapi.yml
- filename: tella-playlists-api-openapi.yml
  format: yaml
  label: Tella Playlists API
  slug: tella-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-playlists-api-openapi.yml
- filename: tella-sources-api-openapi.yml
  format: yaml
  label: Tella Sources API
  slug: tella-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-sources-api-openapi.yml
- filename: tella-tags-api-openapi.yml
  format: yaml
  label: Tella Tags API
  slug: tella-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-tags-api-openapi.yml
- filename: tella-tella-motion-api-openapi.yml
  format: yaml
  label: Tella Tella Motion API
  slug: tella-tella-motion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-tella-motion-api-openapi.yml
- filename: tella-transcription-settings-api-openapi.yml
  format: yaml
  label: Tella Transcription settings API
  slug: tella-transcription-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-transcription-settings-api-openapi.yml
- filename: tella-videos-api-openapi.yml
  format: yaml
  label: Tella Videos API
  slug: tella-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-videos-api-openapi.yml
- filename: tella-voiceovers-api-openapi.yml
  format: yaml
  label: Tella Voiceovers API
  slug: tella-voiceovers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-voiceovers-api-openapi.yml
- filename: tella-webhooks-api-openapi.yml
  format: yaml
  label: Tella Webhooks API
  slug: tella-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-webhooks-api-openapi.yml
- filename: tella-workspace-members-api-openapi.yml
  format: yaml
  label: Tella Workspace members API
  slug: tella-workspace-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tella/openapi/tella-workspace-members-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Tella Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tella secures its APIs with http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Tella
provider_slug: tella
scheme_count: 3
schemes:
- description: API key obtained from your Tella account settings
  header: 'Authorization: Bearer <key>'
  issued_at: https://www.tella.com/settings/api-keys
  key_format: tella_pk_ followed by 32 random alphanumeric characters
  key_prefix: tella_pk_
  name: BearerAuth
  scheme: bearer
  shown_once: true
  sources:
  - openapi/tella-openapi.yml
  type: http
  workspace_scoped: each key works only in the workspace it was created in
- description: A WorkOS access token sent as a Bearer token to /v1 endpoints; a claimed WorkOS agent-registration token authenticates as the Tella user who claimed it, in the workspace named by its org_id claim.
  name: WorkOS access token
  scheme: bearer
  sources:
  - https://www.tella.com/docs/authentication
  - https://www.tella.com/auth.md
  type: http
- authorization_server: https://www.tella.com/.well-known/oauth-authorization-server
  description: The MCP server at https://api.tella.com/mcp uses OAuth 2.1; personal API keys are accepted as Bearer tokens by clients that ask for one.
  name: MCP OAuth 2.1
  protected_resource: https://api.tella.com/.well-known/oauth-protected-resource
  sources:
  - https://www.tella.com/docs/mcp-server
  type: oauth2
slug: tella-authentication
source_filename: tella-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.tella.com/docs/authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: API key obtained from your Tella account settings\n  sources:\n  - openapi/tella-openapi.yml\n  key_prefix: tella_pk_\n  key_format: tella_pk_ followed by 32 random alphanumeric characters\n  header: 'Authorization: Bearer <key>'\n  issued_at: https://www.tella.com/settings/api-keys\n  shown_once: true\n  workspace_scoped: each key works only in the workspace it was created in\n- name: WorkOS access token\n  type: http\n  scheme: bearer\n  description: A WorkOS access token sent as a Bearer token to /v1 endpoints; a claimed WorkOS agent-registration token authenticates as the Tella user who claimed it, in the workspace named by its org_id\n    claim.\n  sources:\n  - https://www.tella.com/docs/authentication\n  - https://www.tella.com/auth.md\n- name: MCP OAuth 2.1\n  type: oauth2\n\
  \  description: The MCP server at https://api.tella.com/mcp uses OAuth 2.1; personal API keys are accepted as Bearer tokens by clients that ask for one.\n  authorization_server: https://www.tella.com/.well-known/oauth-authorization-server\n  protected_resource: https://api.tella.com/.well-known/oauth-protected-resource\n  sources:\n  - https://www.tella.com/docs/mcp-server\ndocs: https://www.tella.com/docs/authentication\nenv_var: TELLA_API_KEY\n"
source_yaml_url: https://artifacts.apis.io/tella/authentication/tella-authentication.yml
summary_line: http · 3 schemes
tags:
- Company
- Video
- Video Editing
- Screen Recording
- Artificial Intelligence
- MCP
- Webhook
- Content Creation
---
