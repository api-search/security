---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: crouton-badges-api-openapi.yml
  format: yaml
  label: Crouton Badges API
  slug: crouton-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-badges-api-openapi.yml
- filename: crouton-lists-api-openapi.yml
  format: yaml
  label: Crouton Lists API
  slug: crouton-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-lists-api-openapi.yml
- filename: crouton-locations-api-openapi.yml
  format: yaml
  label: Crouton Locations API
  slug: crouton-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-locations-api-openapi.yml
- filename: crouton-open-headcount-api-openapi.yml
  format: yaml
  label: Crouton Open Headcount API
  slug: crouton-open-headcount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-open-headcount-api-openapi.yml
- filename: crouton-org-views-api-openapi.yml
  format: yaml
  label: Crouton Org Views API
  slug: crouton-org-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-org-views-api-openapi.yml
- filename: crouton-organization-api-openapi.yml
  format: yaml
  label: Crouton Organization API
  slug: crouton-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-organization-api-openapi.yml
- filename: crouton-people-views-api-openapi.yml
  format: yaml
  label: Crouton People Views API
  slug: crouton-people-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-people-views-api-openapi.yml
- filename: crouton-profiles-api-openapi.yml
  format: yaml
  label: Crouton Profiles API
  slug: crouton-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-profiles-api-openapi.yml
- filename: crouton-teams-api-openapi.yml
  format: yaml
  label: Crouton Teams API
  slug: crouton-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-teams-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Crouton Authentication
name_suffix: Authentication
oauth_flows: []
overview: Crouton secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Crouton
provider_slug: crouton
scheme_count: 2
schemes:
- bearerFormat: API Key
  description: 'Use your Crouton organization API key as a bearer token, for example: `Bearer crouton_sk_live_...`.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/crouton-openapi.yml
  type: http
- description: 'Alternative to bearer auth: send the Crouton organization API key in the `X-Api-Key` header.'
  in: header
  name: apiKeyHeader
  parameter: X-Api-Key
  sources:
  - openapi/crouton-openapi.yml
  type: apiKey
slug: crouton-authentication
source_filename: crouton-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: searched\nsource:\n- openapi/crouton-openapi.yml\n- https://usecrouton.com/developers\ndocs: https://api.usecrouton.com/docs\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: 'Use your Crouton organization API key as a bearer token, for example: `Bearer\n    crouton_sk_live_...`.'\n  sources:\n  - openapi/crouton-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: 'Alternative to bearer auth: send the Crouton organization API key in the `X-Api-Key`\n    header.'\n  sources:\n  - openapi/crouton-openapi.yml\nkey_management:\n  issued_by: organization admin\n  where: Organization Settings → Integrations → API keys\n  docs_text: An admin creates them in Organization Settings, under Integrations. Each key is scoped to the resources it needs, set to read or read-write, and can\
  \ be given an expiry.\n  revocation: An admin can revoke it at any time.\n  expiry: optional, set per key\n  key_prefix_observed_in_spec: crouton_sk_live_\nkey_scoping:\n  note: Keys are scoped to resources plus an access level; not OAuth scopes. Each operation declares x-required-resources and x-required-access in the contract.\n  resources:\n  - directory\n  - org_views\n  - people_views\n  - open_headcount\n  access_levels:\n  - read\n  - read_write\n  user_context: Several write operations state that \"The API key's associated user must be a team administrator\" (or badge administrator).\nmcp_auth:\n  description: 'Docs: \"Add Crouton to your assistant, sign in with your Crouton account, and ask.\" / \"Your assistant never holds a key. It acts as you, and you can disconnect it whenever you like.\"'\n  note: The developer page does not name the sign-in protocol; the MCP endpoint https://api.usecrouton.com/mcp answered 401 unauthenticated in pre-flight (2026-12-14). Not called further.\n\
  \  source: https://usecrouton.com/developers\n"
source_yaml_url: https://artifacts.apis.io/crouton/authentication/crouton-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Operations
- Org Data
- People Operations
- Resource Allocation
- Workforce Planning
- MCP
---
