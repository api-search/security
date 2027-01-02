---
anonymous_access: false
api_key_in: []
api_specs:
- filename: liveblocks-comments-api-openapi.yml
  format: yaml
  label: Liveblocks Comments API
  slug: liveblocks-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-comments-api-openapi.yml
- filename: liveblocks-storage-api-openapi.yml
  format: yaml
  label: Liveblocks Storage API
  slug: liveblocks-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-storage-api-openapi.yml
- filename: liveblocks-yjs-api-openapi.yml
  format: yaml
  label: Liveblocks Yjs API
  slug: liveblocks-yjs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-yjs-api-openapi.yml
- filename: liveblocks-ai-api-openapi.yml
  format: yaml
  label: Liveblocks AI API
  slug: liveblocks-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-ai-api-openapi.yml
- filename: liveblocks-auth-api-openapi.yml
  format: yaml
  label: Liveblocks Auth API
  slug: liveblocks-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-auth-api-openapi.yml
- filename: liveblocks-feeds-api-openapi.yml
  format: yaml
  label: Liveblocks Feeds API
  slug: liveblocks-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-feeds-api-openapi.yml
- filename: liveblocks-groups-api-openapi.yml
  format: yaml
  label: Liveblocks Groups API
  slug: liveblocks-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-groups-api-openapi.yml
- filename: liveblocks-management-api-openapi.yml
  format: yaml
  label: Liveblocks Management API
  slug: liveblocks-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-management-api-openapi.yml
- filename: liveblocks-notifications-api-openapi.yml
  format: yaml
  label: Liveblocks Notifications API
  slug: liveblocks-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-notifications-api-openapi.yml
- filename: liveblocks-room-api-openapi.yml
  format: yaml
  label: Liveblocks Room API
  slug: liveblocks-room-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-room-api-openapi.yml
- filename: liveblocks-version-history-api-openapi.yml
  format: yaml
  label: Liveblocks Version History API
  slug: liveblocks-version-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-version-history-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Liveblocks Authentication
name_suffix: Authentication
oauth_flows: []
overview: Liveblocks secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Liveblocks
provider_slug: liveblocks
scheme_count: 3
schemes:
- description: Project secret key (starts with sk_) for the REST API at https://api.liveblocks.io/v2. Declared in the OpenAPI as apiKey named "Bearer sk_xxx".
  format: Bearer sk_...
  header: Authorization
  in: header
  name: Authorization
  type: apiKey
- description: 'Team-linked Management API access token (Enterprise), created by team owners in the dashboard. Scopes: Read and/or Write ("More granular scopes will be available in a future update"). Expiry 7 days, 30 days, 90 days, 1 year (default) or custom up to 1 year.'
  docs: https://liveblocks.io/docs/platform/management-api
  format: Bearer lbs_...
  header: Authorization
  in: header
  name: ManagementApiAccessToken
  scopes:
  - Read
  - Write
  type: apiKey
- description: Client-side public key (starts with pk_) for prototyping; anonymous connections are capped per plan.
  name: PublicKey
  type: apiKey
slug: liveblocks-authentication
source_filename: liveblocks-authentication.yml
source_heading: Authentication Profile
source_url: https://liveblocks.io/docs/api-reference/authentication
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://liveblocks.io/docs/api-reference/authentication\ndocs: https://liveblocks.io/docs/api-reference/authentication\nsources:\n- https://liveblocks.io/docs/api-reference/authentication\n- https://liveblocks.io/docs/api-reference/authentication/permissions\n- https://liveblocks.io/docs/platform/management-api\n- https://liveblocks.io/openapi.json\nsummary:\n  types:\n  - apiKey\n  count: 3\nschemes:\n- name: Authorization\n  type: apiKey\n  in: header\n  header: Authorization\n  format: Bearer sk_...\n  description: Project secret key (starts with sk_) for the REST API at https://api.liveblocks.io/v2. Declared in the OpenAPI as apiKey named\n    \"Bearer sk_xxx\".\n- name: ManagementApiAccessToken\n  type: apiKey\n  in: header\n  header: Authorization\n  format: Bearer lbs_...\n  description: 'Team-linked Management API access token (Enterprise), created by team owners in the dashboard. Scopes: Read and/or Write (\"More\n\
  \    granular scopes will be available in a future update\"). Expiry 7 days, 30 days, 90 days, 1 year (default) or custom up to 1 year.'\n  scopes:\n  - Read\n  - Write\n  docs: https://liveblocks.io/docs/platform/management-api\n- name: PublicKey\n  type: apiKey\n  description: Client-side public key (starts with pk_) for prototyping; anonymous connections are capped per plan.\nclient_auth:\n  id_tokens: Your backend calls identify-user to issue an ID token; permissions are set per room (defaultAccesses, groupsAccesses, usersAccesses).\n  access_tokens: Your backend calls authorize-user to issue an access token carrying room permissions.\n  permission_values:\n  - comments:private:read\n  - comments:private:write\n  - comments:public:read\n  - comments:public:write\n  - comments:read\n  - comments:write\n  - feeds:read\n  - feeds:write\n  - room:read\n  - room:write\n  - storage:read\n  - storage:write\n  docs: https://liveblocks.io/docs/api-reference/authentication/permissions\nwebhook_secret:\
  \ whsec_ prefixed signing secret\n"
source_yaml_url: https://artifacts.apis.io/liveblocks/authentication/liveblocks-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Real-Time
- Collaboration
- Multiplayer
- Presence
- CRDT
- Yjs
- Comments
- Threads
- Notification
- WebSocket
---
