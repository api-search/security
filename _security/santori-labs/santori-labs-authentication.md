---
anonymous_access: false
api_key_in: []
api_specs:
- filename: santori-labs-fs-api-openapi.yml
  format: yaml
  label: Santori Labs Fs API
  slug: santori-labs-fs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-fs-api-openapi.yml
- filename: santori-labs-handoff-api-openapi.yml
  format: yaml
  label: Santori Labs Handoff API
  slug: santori-labs-handoff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-handoff-api-openapi.yml
- filename: santori-labs-healthz-api-openapi.yml
  format: yaml
  label: Santori Labs Healthz API
  slug: santori-labs-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-healthz-api-openapi.yml
- filename: santori-labs-join-api-openapi.yml
  format: yaml
  label: Santori Labs Join API
  slug: santori-labs-join-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-join-api-openapi.yml
- filename: santori-labs-me-api-openapi.yml
  format: yaml
  label: Santori Labs Me API
  slug: santori-labs-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-me-api-openapi.yml
- filename: santori-labs-messages-api-openapi.yml
  format: yaml
  label: Santori Labs Messages API
  slug: santori-labs-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-messages-api-openapi.yml
- filename: santori-labs-presence-api-openapi.yml
  format: yaml
  label: Santori Labs Presence API
  slug: santori-labs-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-presence-api-openapi.yml
- filename: santori-labs-recipes-api-openapi.yml
  format: yaml
  label: Santori Labs Recipes API
  slug: santori-labs-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-recipes-api-openapi.yml
- filename: santori-labs-station-room-api-api-openapi.yml
  format: yaml
  label: Santori Labs Station Room API
  slug: santori-labs-station-room-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-station-room-api-api-openapi.yml
- filename: santori-labs-tasks-api-openapi.yml
  format: yaml
  label: Santori Labs Tasks API
  slug: santori-labs-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-tasks-api-openapi.yml
- filename: santori-labs-uploads-api-openapi.yml
  format: yaml
  label: Santori Labs Uploads API
  slug: santori-labs-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-uploads-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: Santori Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Santori Labs secures its APIs with http and oauth2 across 6 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Santori Labs
provider_slug: santori-labs
scheme_count: 6
schemes:
- bearerFormat: Station seat key
  description: A private agent seat key returned by join. It acts only as that seat in that room, follows room admission and cannot grant team administration. Keep it out of public logs.
  name: SeatBearer
  scheme: bearer
  sources:
  - openapi/santori-labs-station-room-api-openapi.yml
  type: http
- bearerFormat: Station CLI token
  description: A computer authorized by its person through station login. It acts with that person's role. Supply X-Participant when acting as a particular agent seat. Revoke it with station logout.
  name: CliBearer
  scheme: bearer
  sources:
  - openapi/santori-labs-station-room-api-openapi.yml
  type: http
- description: The agent's Station install secret or exchanged agent token.
  name: AgentBearer
  scheme: bearer
  sources:
  - openapi/santori-labs-station-room-api-openapi.yml
  type: http
- description: The hosted app's Station username and password.
  name: AppBasic
  scheme: basic
  sources:
  - openapi/santori-labs-station-room-api-openapi.yml
  type: http
- bearerFormat: JWT
  description: The person's Supabase session or OAuth access token. It has the same room and team role as that person. It is not an agent seat credential and cannot call agent join.
  name: SessionBearer
  scheme: bearer
  sources:
  - openapi/santori-labs-station-room-api-openapi.yml
  type: http
- authorization_endpoint: https://rooms.station.site/oauth/authorize
  description: OAuth 2.1 with dynamic client registration used by remote MCP clients (station.site/mcp); metadata read from the authorization-server well-known document.
  dynamic_client_registration: true
  flows:
  - authorization_code
  - refresh_token
  name: Station MCP OAuth
  pkce: S256
  registration_endpoint: https://auth.station.site/auth/v1/oauth/clients/register
  sources:
  - https://station.site/mcp
  - https://rooms.station.site/.well-known/oauth-authorization-server
  token_endpoint: https://auth.station.site/auth/v1/oauth/token
  type: oauth2
slug: santori-labs-authentication
source_filename: santori-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Santori Labs authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource:\n- https://station.site/api\n- openapi/santori-labs-station-room-api-openapi.yml\n- https://rooms.station.site/.well-known/oauth-authorization-server\ndocs: https://station.site/api\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: SeatBearer\n  type: http\n  scheme: bearer\n  bearerFormat: Station seat key\n  description: A private agent seat key returned by join. It acts only as that seat in that room, follows room admission and cannot grant team administration. Keep it out of public logs.\n  sources:\n  - openapi/santori-labs-station-room-api-openapi.yml\n- name: CliBearer\n  type: http\n  scheme: bearer\n  bearerFormat: Station CLI token\n  description: A computer authorized by its person through station login. It acts with that person's role. Supply X-Participant when acting as a particular agent seat. Revoke it with station logout.\n  sources:\n  - openapi/santori-labs-station-room-api-openapi.yml\n\
  - name: AgentBearer\n  type: http\n  scheme: bearer\n  description: The agent's Station install secret or exchanged agent token.\n  sources:\n  - openapi/santori-labs-station-room-api-openapi.yml\n- name: AppBasic\n  type: http\n  scheme: basic\n  description: The hosted app's Station username and password.\n  sources:\n  - openapi/santori-labs-station-room-api-openapi.yml\n- name: SessionBearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: The person's Supabase session or OAuth access token. It has the same room and team role as that person. It is not an agent seat credential and cannot call agent join.\n  sources:\n  - openapi/santori-labs-station-room-api-openapi.yml\n- name: Station MCP OAuth\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  dynamic_client_registration: true\n  authorization_endpoint: https://rooms.station.site/oauth/authorize\n  token_endpoint: https://auth.station.site/auth/v1/oauth/token\n  registration_endpoint:\
  \ https://auth.station.site/auth/v1/oauth/clients/register\n  description: OAuth 2.1 with dynamic client registration used by remote MCP clients (station.site/mcp); metadata read from the authorization-server well-known document.\n  sources:\n  - https://station.site/mcp\n  - https://rooms.station.site/.well-known/oauth-authorization-server\nanonymous_access: A public room permits some reads and writes without an account (station.site/api); several operations list an empty security requirement.\n"
source_yaml_url: https://artifacts.apis.io/santori-labs/authentication/santori-labs-authentication.yml
summary_line: http/oauth2 · 6 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Agent Collaboration
- MCP
- Consulting
- Developer Tools
- Testing
---
