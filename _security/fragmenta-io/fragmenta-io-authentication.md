---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fragmenta-io-fragmenta-server-api-openapi.yml
  format: yaml
  label: Fragmenta Fragmenta.Server API
  slug: fragmenta-io-fragmenta-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fragmenta-io/openapi/fragmenta-io-fragmenta-server-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Fragmenta Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fragmenta secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Fragmenta
provider_slug: fragmenta-io
scheme_count: 1
schemes:
- description: API token created in Settings → API (frg_...).
  header: 'Authorization: Bearer frg_...'
  name: token
  scheme: bearer
  sources:
  - openapi/fragmenta-io-openapi.yml
  - https://app.fragmenta.io/docs/api
  token_prefix: frg_
  type: http
slug: fragmenta-io-authentication
source_filename: fragmenta-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://app.fragmenta.io/openapi/v1.json\ndocs: https://app.fragmenta.io/docs/api\nsummary:\n  types:\n  - http\nschemes:\n- name: token\n  type: http\n  scheme: bearer\n  description: API token created in Settings → API (frg_...).\n  token_prefix: frg_\n  header: 'Authorization: Bearer frg_...'\n  sources:\n  - openapi/fragmenta-io-openapi.yml\n  - https://app.fragmenta.io/docs/api\nissuance: \"Create a token in the app: Settings → API → New token. Choose a name, whether it can only read or also change things, and how long it stays valid. The token is shown only once; store it somewhere safe.\"\naccess_levels:\n- name: read\n  description: Read tokens can only call GET routes.\n- name: write\n  description: Write tokens can also create, change and delete.\nrevocation: You can revoke a token at any time in the same screen.\nplan_requirement: Available on paid plans (Personal and Team). Tokens stop working while the subscription\
  \ is inactive and come back when it is renewed.\nexcluded_surface: Account, billing, team management and the tokens themselves are not available through the API.\nmcp:\n  endpoint: https://app.fragmenta.io/mcp\n  transport: streamable-http\n  description: \"MCP clients open the Fragmenta login and the user allows access once (interactive sign-in); clients that cannot sign in can send an API token instead (Authorization: Bearer frg_...). Connected assistants are listed in Settings → API, where they can be disconnected.\"\nnote: The documentation is the OpenAPI info.description rendered by Redoc at https://app.fragmenta.io/docs/api; the docs do not name the MCP sign-in protocol, so no OAuth scheme is asserted.\n"
source_yaml_url: https://artifacts.apis.io/fragmenta-io/authentication/fragmenta-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Project Management
- Task Management
- Kanban
- Productivity
- Collaboration
- MCP
- AI Assistants
---
