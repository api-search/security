---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: me-sh-activity-api-openapi.yml
  format: yaml
  label: Mesh Activity API
  slug: me-sh-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-activity-api-openapi.yml
- filename: me-sh-contacts-api-openapi.yml
  format: yaml
  label: Mesh Contacts API
  slug: me-sh-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-contacts-api-openapi.yml
- filename: me-sh-enrichment-api-openapi.yml
  format: yaml
  label: Mesh Enrichment API
  slug: me-sh-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-enrichment-api-openapi.yml
- filename: me-sh-groups-api-openapi.yml
  format: yaml
  label: Mesh Groups API
  slug: me-sh-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-groups-api-openapi.yml
- filename: me-sh-notes-api-openapi.yml
  format: yaml
  label: Mesh Notes API
  slug: me-sh-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-notes-api-openapi.yml
- filename: me-sh-reconnect-api-openapi.yml
  format: yaml
  label: Mesh Reconnect API
  slug: me-sh-reconnect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-reconnect-api-openapi.yml
- filename: me-sh-search-api-openapi.yml
  format: yaml
  label: Mesh Search API
  slug: me-sh-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-search-api-openapi.yml
- filename: me-sh-timeline-api-openapi.yml
  format: yaml
  label: Mesh Timeline API
  slug: me-sh-timeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-timeline-api-openapi.yml
auth_types:
- http
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Mesh Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mesh secures its APIs with http and apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Mesh
provider_slug: me-sh
scheme_count: 2
schemes:
- base_url: https://backend.me.sh/api/v1
  description: Personal API key (`mesh_sk_*`) or OAuth access token. Reads need the `contacts:read` scope, writes `contacts:write`.
  docs_quote: 'New API keys use Authorization: Bearer and can be scoped read-only or read/write.'
  in: header
  key_issuance: Settings > API Keys in the Mesh app; each key is scoped Read-only or Read/write.
  key_prefix: mesh_sk_
  name: bearerAuth
  parameter: Authorization
  scheme: bearer
  sources:
  - https://backend.me.sh/openapi/public
  - https://library.me.sh/knowledge-base/mesh-api/
  status: current
  type: http
- description: API key prefixed with `ApiKey `. Generate one [here](https://app.me.sh/settings/api-keys).
  docs_quote: 'Existing keys continue to work until their original expiry and use Authorization: ApiKey .'
  in: header
  name: apiKey
  note: The scheme of the previous (beta) API on api.me.sh / search.me.sh / activity.me.sh, which is what openapi/me-sh-openapi.yml describes. Superseded by bearerAuth on backend.me.sh/api/v1 from 2026-10-08.
  parameter: Authorization
  sources:
  - openapi/me-sh-openapi.yml
  - https://library.me.sh/2026/10/07/upcoming-changes-to-the-mesh-api-and-integrations/
  status: legacy
  type: apiKey
slug: me-sh-authentication
source_filename: me-sh-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://library.me.sh/knowledge-base/mesh-api/\ndocs: https://library.me.sh/knowledge-base/mesh-api/\nalso_read:\n- https://library.me.sh/2026/10/07/upcoming-changes-to-the-mesh-api-and-integrations/\n- https://backend.me.sh/openapi/public\nsummary:\n  types:\n  - http\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  in: header\n  parameter: Authorization\n  status: current\n  description: 'Personal API key (`mesh_sk_*`) or OAuth access token. Reads need the `contacts:read` scope, writes `contacts:write`.'\n  key_prefix: mesh_sk_\n  key_issuance: Settings > API Keys in the Mesh app; each key is scoped Read-only or Read/write.\n  docs_quote: 'New API keys use Authorization: Bearer and can be scoped read-only or read/write.'\n  base_url: https://backend.me.sh/api/v1\n  sources:\n  - https://backend.me.sh/openapi/public\n  - https://library.me.sh/knowledge-base/mesh-api/\n\
  - name: apiKey\n  type: apiKey\n  in: header\n  parameter: Authorization\n  status: legacy\n  description: API key prefixed with `ApiKey `. Generate one [here](https://app.me.sh/settings/api-keys).\n  docs_quote: 'Existing keys continue to work until their original expiry and use Authorization: ApiKey .'\n  note: The scheme of the previous (beta) API on api.me.sh / search.me.sh / activity.me.sh, which is what openapi/me-sh-openapi.yml describes. Superseded by bearerAuth on backend.me.sh/api/v1 from 2026-10-08.\n  sources:\n  - openapi/me-sh-openapi.yml\n  - https://library.me.sh/2026/10/07/upcoming-changes-to-the-mesh-api-and-integrations/\nguidance:\n- Keep your API key private. Do not put it in client-side code or share it in a public repository.\n- Start with a read-only key while you are testing a new workflow.\n"
source_yaml_url: https://artifacts.apis.io/me-sh/authentication/me-sh-authentication.yml
summary_line: http/apiKey · 2 schemes
tags:
- Company
- CRM
- Personal CRM
- Contacts
- Relationship Management
- Productivity
- Networking
---
