---
anonymous_access: false
api_key_in: []
api_specs:
- filename: plannie-io-activity-api-openapi.yml
  format: yaml
  label: Plannie Activity API
  slug: plannie-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-activity-api-openapi.yml
- filename: plannie-io-check-ins-api-openapi.yml
  format: yaml
  label: Plannie Check Ins API
  slug: plannie-io-check-ins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-check-ins-api-openapi.yml
- filename: plannie-io-chores-api-openapi.yml
  format: yaml
  label: Plannie Chores API
  slug: plannie-io-chores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-chores-api-openapi.yml
- filename: plannie-io-events-api-openapi.yml
  format: yaml
  label: Plannie Events API
  slug: plannie-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-events-api-openapi.yml
- filename: plannie-io-files-api-openapi.yml
  format: yaml
  label: Plannie Files API
  slug: plannie-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-files-api-openapi.yml
- filename: plannie-io-lists-api-openapi.yml
  format: yaml
  label: Plannie Lists API
  slug: plannie-io-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-lists-api-openapi.yml
- filename: plannie-io-meals-api-openapi.yml
  format: yaml
  label: Plannie Meals API
  slug: plannie-io-meals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-meals-api-openapi.yml
- filename: plannie-io-members-api-openapi.yml
  format: yaml
  label: Plannie Members API
  slug: plannie-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-members-api-openapi.yml
- filename: plannie-io-recipes-api-openapi.yml
  format: yaml
  label: Plannie Recipes API
  slug: plannie-io-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-recipes-api-openapi.yml
- filename: plannie-io-tasks-api-openapi.yml
  format: yaml
  label: Plannie Tasks API
  slug: plannie-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-tasks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Plannie Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Plannie secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Plannie
provider_slug: plannie-io
scheme_count: 2
schemes:
- description: fam_live_… API key
  expiry: A key with no expiry never expires on its own; it can still be revoked at any time.
  header: 'Authorization: Bearer fam_live_…'
  issuance: A household member creates keys in the app under Settings → Integrations, with a name, one or more scopes, and an optional expiry.
  key_prefix: fam_live_
  key_statuses:
  - active
  - expired
  - revoked
  - subscription_lapsed
  - api_plan_required
  name: bearerAuth
  non_interactive: true
  scheme: bearer
  sources:
  - openapi/plannie-io-openapi.yml
  type: http
- client_types: public clients only
  consent: Only adult members can connect an assistant, and the household needs the Premium + MCP plan.
  description: OAuth 2.1 authorization code + PKCE (S256) for MCP clients; public clients only.
  discovery: protected-resource metadata, then authorization-server metadata, then dynamic client registration or a client ID metadata document
  flows:
  - authorizationUrl: https://api.plannie.io/oauth/authorize
    flow: authorizationCode
    scopes: 13
    tokenUrl: https://api.plannie.io/oauth/token
  name: oauth2
  pkce: S256
  sources:
  - openapi/plannie-io-openapi.yml
  type: oauth2
  unauthenticated_mcp: 401 with a WWW-Authenticate header
slug: plannie-io-authentication
source_filename: plannie-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://api.plannie.io/docs\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: fam_live_… API key\n  sources:\n  - openapi/plannie-io-openapi.yml\n  key_prefix: fam_live_\n  header: 'Authorization: Bearer fam_live_…'\n  issuance: A household member creates keys in the app under Settings → Integrations,\n    with a name, one or more scopes, and an optional expiry.\n  expiry: A key with no expiry never expires on its own; it can still be revoked at\n    any time.\n  key_statuses:\n  - active\n  - expired\n  - revoked\n  - subscription_lapsed\n  - api_plan_required\n  non_interactive: true\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.plannie.io/oauth/authorize\n    tokenUrl: https://api.plannie.io/oauth/token\n    scopes: 13\n  description: OAuth 2.1 authorization\
  \ code + PKCE (S256) for MCP clients; public\n    clients only.\n  sources:\n  - openapi/plannie-io-openapi.yml\n  pkce: S256\n  client_types: public clients only\n  discovery: protected-resource metadata, then authorization-server metadata, then\n    dynamic client registration or a client ID metadata document\n  consent: Only adult members can connect an assistant, and the household needs the\n    Premium + MCP plan.\n  unauthenticated_mcp: 401 with a WWW-Authenticate header\ndocs: https://api.plannie.io/docs\nplan_requirement: API and MCP access needs the Premium + MCP plan.\nsee_also:\n- https://plannie.io/developers/\n"
source_yaml_url: https://artifacts.apis.io/plannie-io/authentication/plannie-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Family Calendar
- Calendar Sync
- Household Organization
- Productivity
- Model Context Protocol
- AI Assistants
---
