---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nowadays-admin-api-openapi.yml
  format: yaml
  label: Nowadays Admin API
  slug: nowadays-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowadays/openapi/nowadays-admin-api-openapi.yml
- filename: nowadays-events-api-openapi.yml
  format: yaml
  label: Nowadays Events API
  slug: nowadays-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowadays/openapi/nowadays-events-api-openapi.yml
auth_types: []
description: 'Nowadays exposes two authenticated surfaces that are provisioned differently.

  The REST API at api.nowadays.ai authenticates with an API key sent in the

  `x-api-key` request header — keys are issued by the Nowadays team on request

  (support@nowadays.ai), act as the person they are issued to, and reach only

  the events that person can open in the dashboard. The MCP server at

  api.nowadays.ai/mcp authenticates with OAuth 2.1 (authorization code with PKCE)

  and uses Dynamic Client Registration, so an MCP client registers itself and

  the user signs in through their existing Nowadays identity (Google or company

  SSO); there is no shared secret to store.

  '
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Nowadays Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nowadays declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Nowadays
provider_slug: nowadays
scheme_count: 2
schemes:
- applies_to:
  - https://api.nowadays.ai/v1/events
  - https://api.nowadays.ai/v1/events/{id}
  - https://api.nowadays.ai/v1/admin/audit
  display_once: true
  failures:
    insufficient_scope: 403 Forbidden
    missing_or_invalid: 401 Unauthorized
  header: x-api-key
  in: header
  issued_by: Nowadays team on request (support@nowadays.ai)
  name: x-api-key
  rotation: Request a new key and revoke the old one; revocation takes effect immediately.
  scope_model: Each key carries one or more scopes (events, audit_events) and is bound to a single organization. A key issued with the events scope acts as its owner-person and reaches only the events that person can open. A key issued with the audit_events scope belongs to the organization rather than a single person.
  source: https://docs.nowadays.ai/api/authentication.md
  type: apiKey
- applies_to:
  - https://api.nowadays.ai/mcp
  dynamic_client_registration: true
  endpoint: https://api.nowadays.ai/mcp
  flow: authorizationCode
  identity_providers:
  - Google
  - company SSO
  name: oauth2
  note: The MCP server is OAuth-protected and uses Dynamic Client Registration, so there is no pre-provisioned client_id or secret. On first connect the client opens a browser and the user authorises access with their existing Nowadays identity.
  pkce: required
  source: https://docs.nowadays.ai/mcp/connecting.md
  type: oauth2
slug: nowadays-authentication
source_filename: nowadays-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.nowadays.ai/api/authentication.md\ndocs: https://docs.nowadays.ai/api/authentication\nname: Nowadays authentication\ndescription: |\n  Nowadays exposes two authenticated surfaces that are provisioned differently.\n  The REST API at api.nowadays.ai authenticates with an API key sent in the\n  `x-api-key` request header — keys are issued by the Nowadays team on request\n  (support@nowadays.ai), act as the person they are issued to, and reach only\n  the events that person can open in the dashboard. The MCP server at\n  api.nowadays.ai/mcp authenticates with OAuth 2.1 (authorization code with PKCE)\n  and uses Dynamic Client Registration, so an MCP client registers itself and\n  the user signs in through their existing Nowadays identity (Google or company\n  SSO); there is no shared secret to store.\nschemes:\n  - name: x-api-key\n    type: apiKey\n    in: header\n    header: x-api-key\n    issued_by: Nowadays team\
  \ on request (support@nowadays.ai)\n    scope_model: Each key carries one or more scopes (events, audit_events) and\n      is bound to a single organization. A key issued with the events scope\n      acts as its owner-person and reaches only the events that person can\n      open. A key issued with the audit_events scope belongs to the organization\n      rather than a single person.\n    applies_to:\n      - https://api.nowadays.ai/v1/events\n      - https://api.nowadays.ai/v1/events/{id}\n      - https://api.nowadays.ai/v1/admin/audit\n    failures:\n      missing_or_invalid: 401 Unauthorized\n      insufficient_scope: 403 Forbidden\n    rotation: Request a new key and revoke the old one; revocation takes effect\n      immediately.\n    display_once: true\n    source: https://docs.nowadays.ai/api/authentication.md\n  - name: oauth2\n    type: oauth2\n    flow: authorizationCode\n    pkce: required\n    dynamic_client_registration: true\n    endpoint: https://api.nowadays.ai/mcp\n   \
  \ identity_providers:\n      - Google\n      - company SSO\n    applies_to:\n      - https://api.nowadays.ai/mcp\n    note: The MCP server is OAuth-protected and uses Dynamic Client Registration,\n      so there is no pre-provisioned client_id or secret. On first connect the\n      client opens a browser and the user authorises access with their existing\n      Nowadays identity.\n    source: https://docs.nowadays.ai/mcp/connecting.md\nnotes:\n  - REST API keys and MCP OAuth identities are separate — an MCP-connected\n    agent acts as the signed-in user; a REST key acts as its owner and never\n    requires an interactive step.\n  - A `GET` or `PATCH` against an event the key cannot reach returns 404 rather\n    than 403, by design, so another organization's data is never inferred.\n"
source_yaml_url: https://artifacts.apis.io/nowadays/authentication/nowadays-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Event Planning
- Corporate Events
- Venue Sourcing
- Hospitality
- RFP
- Event
- Meetings
- MCP
---
