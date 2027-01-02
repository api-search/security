---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: arketa-classes-api-openapi.yml
  format: yaml
  label: Arketa Classes API
  slug: arketa-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-classes-api-openapi.yml
- filename: arketa-clients-api-openapi.yml
  format: yaml
  label: Arketa Clients API
  slug: arketa-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-clients-api-openapi.yml
- filename: arketa-content-api-openapi.yml
  format: yaml
  label: Arketa Content API
  slug: arketa-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-content-api-openapi.yml
- filename: arketa-discovery-api-openapi.yml
  format: yaml
  label: Arketa Discovery API
  slug: arketa-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-discovery-api-openapi.yml
- filename: arketa-locations-api-openapi.yml
  format: yaml
  label: Arketa Locations API
  slug: arketa-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-locations-api-openapi.yml
- filename: arketa-markdown-mirrors-api-openapi.yml
  format: yaml
  label: Arketa Markdown mirrors API
  slug: arketa-markdown-mirrors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-markdown-mirrors-api-openapi.yml
- filename: arketa-partner-api-api-openapi.yml
  format: yaml
  label: Arketa Partner API
  slug: arketa-partner-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-partner-api-api-openapi.yml
- filename: arketa-purchases-api-openapi.yml
  format: yaml
  label: Arketa Purchases API
  slug: arketa-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-purchases-api-openapi.yml
- filename: arketa-referrals-api-openapi.yml
  format: yaml
  label: Arketa Referrals API
  slug: arketa-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-referrals-api-openapi.yml
- filename: arketa-reservations-api-openapi.yml
  format: yaml
  label: Arketa Reservations API
  slug: arketa-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-reservations-api-openapi.yml
- filename: arketa-rooms-api-openapi.yml
  format: yaml
  label: Arketa Rooms API
  slug: arketa-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-rooms-api-openapi.yml
- filename: arketa-graph-ql-api-openapi.yml
  format: yaml
  label: Arketa Graph QL API
  slug: arketa-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arketa/openapi/arketa-graph-ql-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Arketa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Arketa secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Arketa
provider_slug: arketa
scheme_count: 2
schemes:
- description: Studio API key sent as X-API-Key.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/arketa-partner-openapi.yml
  - openapi/arketa-website-openapi.yml
  type: apiKey
- bearerFormat: JWT
  description: The same studio API key sent as Authorization Bearer.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/arketa-partner-openapi.yml
  - openapi/arketa-website-openapi.yml
  type: http
slug: arketa-authentication
source_filename: arketa-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://www.arketa.com/developers\ndocs: https://www.arketa.com/developers\ndocs_additional:\n- https://help.arketa.com/settings/integrations/api\n- https://help.arketa.com/settings/integrations/zapier\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  note: 'The Partner API key is one studio-generated secret accepted either as `Authorization: Bearer {api_key}` or as `X-API-Key: {api_key}`. The spec labels the bearer scheme bearerFormat JWT, but the docs describe the bearer value as the API key itself. No OAuth is documented for the REST API. Published website content (/api/*, markdown mirrors, llms.txt) needs no authentication.'\nkey_management:\n  issuance: \"Studio owners generate a key in the Arketa dashboard under Settings → Integrations → Generate API Key.\"\n  storage_guidance: 'Treat it like a password; there is no public, unauthenticated access to studio data.'\n  multiple_keys: \"You can create\
  \ more than one API key (for example, separate keys per location or team). Deleting a key in Arketa revokes it immediately.\"\n  revocation: Deleting a key in the dashboard revokes it immediately (stated on the Zapier help page).\n  scoping: Every Partner API path is scoped by partner ID; the key is used with the Partner ID.\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Studio API key sent as X-API-Key.\n  sources:\n  - openapi/arketa-partner-openapi.yml\n  - openapi/arketa-website-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: The same studio API key sent as Authorization Bearer.\n  sources:\n  - openapi/arketa-partner-openapi.yml\n  - openapi/arketa-website-openapi.yml\nother_surfaces:\n- surface: Studio reporting MCP connector (https://reporting-mcp.arketa.com/mcp)\n  auth: Sign in with your Arketa account (each person signs in with their own Arketa login; access follows staff\
  \ role).\n- surface: Help Center MCP server (https://help.arketa.com/mcp)\n  auth: none (public, read-only)\n- surface: Website MCP endpoint (https://www.arketa.com/api/mcp)\n  auth: Arketa admin login required for creating, editing or deleting content.\n"
source_yaml_url: https://artifacts.apis.io/arketa/authentication/arketa-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Fitness
- Wellness
- Studio Management
- Booking
- Payments
- Scheduling
- Marketing Automation
- MCP
---
