---
anonymous_access: false
api_key_in: []
api_specs:
- filename: flitch-io-audit-api-openapi.yml
  format: yaml
  label: Flitch Audit API
  slug: flitch-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-audit-api-openapi.yml
- filename: flitch-io-calculations-api-openapi.yml
  format: yaml
  label: Flitch Calculations API
  slug: flitch-io-calculations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-calculations-api-openapi.yml
- filename: flitch-io-changes-api-openapi.yml
  format: yaml
  label: Flitch Changes API
  slug: flitch-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-changes-api-openapi.yml
- filename: flitch-io-connections-api-openapi.yml
  format: yaml
  label: Flitch Connections API
  slug: flitch-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-connections-api-openapi.yml
- filename: flitch-io-dashboards-api-openapi.yml
  format: yaml
  label: Flitch Dashboards API
  slug: flitch-io-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-dashboards-api-openapi.yml
- filename: flitch-io-datasets-api-openapi.yml
  format: yaml
  label: Flitch Datasets API
  slug: flitch-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-datasets-api-openapi.yml
- filename: flitch-io-me-api-openapi.yml
  format: yaml
  label: Flitch Me API
  slug: flitch-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-me-api-openapi.yml
- filename: flitch-io-space-api-openapi.yml
  format: yaml
  label: Flitch Space API
  slug: flitch-io-space-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-space-api-openapi.yml
- filename: flitch-io-tables-api-openapi.yml
  format: yaml
  label: Flitch Tables API
  slug: flitch-io-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-tables-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Flitch Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flitch declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Flitch
provider_slug: flitch-io
scheme_count: 2
schemes:
- credentials:
  - belongs_to: An application
    default_expiry: 90 days
    expiry_options:
    - 30 days
    - 90 days
    - 1 year
    - no expiry
    expiry_warning: Flitch emails 14 days, 7 days, and 1 day before it lapses
    issuance: Keys are created from the settings UI only. A key can never mint another key.
    issued_at: https://app.flitch.io/settings/api-keys
    kind: api-key
    prefix: flk_live_
    resource_allowlist: Everything (whole space) or Only selected datasets; anything else returns 403
    revocation: Revoke stops a key on its very next request, with no cache grace period.
    rotation: Two keys can be live at once, so rotation needs no downtime
    scopes_apply: true
    secret_display: shown once, on creation, and is not retrievable afterwards
  - belongs_to: A person
    kind: session-token
    note: Carries the access its owner already has through space membership; endpoints not scoped to a single resource need a teamId.
    obtained_from: sign in against the auth API and read the token from the set-auth-token response header
    scopes_apply: false
  description: Every request carries a bearer token. Two kinds of token are accepted -- an API key or a session token.
  format: 'Authorization: Bearer <token>'
  header: Authorization
  in: header
  name: bearerAuth
  scheme: bearer
  type: http
- applies_to: https://app.flitch.io/api/mcp
  authorization_servers:
  - https://app.flitch.io/api/auth
  description: The remote MCP server is OAuth-protected; its RFC 9728 protected-resource metadata names the authorization server and scopes.
  evidence: https://app.flitch.io/.well-known/oauth-protected-resource
  evidence_status: 200
  name: mcp-oauth
  scopes:
  - data:read
  - data:write
  - artifacts:read
  - artifacts:write
  type: oauth2
slug: flitch-io-authentication
source_filename: flitch-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Flitch authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.flitch.io/llms-full.txt\nsource_page: https://docs.flitch.io/api/authentication\nsource_note: The page is listed in docs.flitch.io/llms.txt but its HTML and .md URLs answered HTTP 404 on 2026-12-25; its full text (with its Source line) was read from llms-full.txt (HTTP 200).\ndocs: https://docs.flitch.io/api/authentication\nspec: openapi/flitch-io-openapi.yml\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <token>'\n  description: Every request carries a bearer token. Two kinds of token are accepted -- an API key or a session token.\n  credentials:\n  - kind: api-key\n    prefix: flk_live_\n    belongs_to: An application\n    scopes_apply: true\n    issued_at: https://app.flitch.io/settings/api-keys\n    issuance: Keys are created from the settings UI only. A key can never mint another key.\n    expiry_options:\
  \ [30 days, 90 days, 1 year, no expiry]\n    default_expiry: 90 days\n    expiry_warning: Flitch emails 14 days, 7 days, and 1 day before it lapses\n    rotation: Two keys can be live at once, so rotation needs no downtime\n    revocation: Revoke stops a key on its very next request, with no cache grace period.\n    secret_display: shown once, on creation, and is not retrievable afterwards\n    resource_allowlist: Everything (whole space) or Only selected datasets; anything else returns 403\n  - kind: session-token\n    belongs_to: A person\n    scopes_apply: false\n    obtained_from: sign in against the auth API and read the token from the set-auth-token response header\n    note: Carries the access its owner already has through space membership; endpoints not scoped to a single resource need a teamId.\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://app.flitch.io/api/mcp\n  description: The remote MCP server is OAuth-protected; its RFC 9728 protected-resource metadata names\
  \ the authorization server and scopes.\n  authorization_servers: [https://app.flitch.io/api/auth]\n  scopes: [data:read, data:write, artifacts:read, artifacts:write]\n  evidence: https://app.flitch.io/.well-known/oauth-protected-resource\n  evidence_status: 200\nerrors:\n  missing_or_invalid: 401 unauthorized (an expired key returns 401 naming the date it expired)\n  out_of_scope: 403 forbidden\n"
source_yaml_url: https://artifacts.apis.io/flitch-io/authentication/flitch-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Business Intelligence
- Dashboards
- Analytics
- Artificial Intelligence
- App Builder
- Workflows
- MCP
- Data Integration
---
