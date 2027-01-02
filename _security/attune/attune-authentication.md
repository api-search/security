---
anonymous_access: false
api_key_in: []
api_specs:
- filename: attune-account-api-openapi.yml
  format: yaml
  label: Attune Account API
  slug: attune-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attune/openapi/attune-account-api-openapi.yml
- filename: attune-system-api-openapi.yml
  format: yaml
  label: Attune System API
  slug: attune-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attune/openapi/attune-system-api-openapi.yml
- filename: attune-tenant-api-openapi.yml
  format: yaml
  label: Attune Tenant API
  slug: attune-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attune/openapi/attune-tenant-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Attune Authentication
name_suffix: Authentication
oauth_flows: []
overview: Attune secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Attune
provider_slug: attune
scheme_count: 3
schemes:
- description: Services call Tidegate's HTTP API using an API key passed as a bearer token in the Authorization header ("Never put an API key in a URL"). Keys are issued by admins on Settings > Keys.
  expiry: Keys don't expire automatically; revocation takes effect immediately.
  key_binding: Each key is fixed at creation to at most one app and exactly one environment (default production).
  key_prefix: tg_
  key_roles:
  - description: Can reserve and settle spend, and read meters, prices, budgets, and spend reports.
    name: spender
  - description: All spender permissions plus define apps, meters, prices, and budgets.
    name: manager
  limitations: API keys cannot list, create, or revoke other keys.
  name: bearer
  rotation: Create a new key, deploy it, then revoke the old one.
  scheme: bearer
  sources:
  - openapi/attune-tidegate-openapi.yml
  - https://attune.inc/tidegate/docs/keys
  type: http
- applies_to: https://tidegate.attune.inc/mcp
  description: The remote MCP server at https://tidegate.attune.inc/mcp uses OAuth sign-in; clients discover the authorization server automatically from the server's 401 challenge. Agent authorizations refresh as they work (each refresh extends access by 30 days) and expire after 30 idle days. Not declared in the OpenAPI document; no scope list is published.
  name: mcp-oauth
  sources:
  - https://attune.inc/tidegate/docs/agents
  type: oauth2
- description: People sign in to the web app with Google (Gmail or Google Workspace) or GitHub; this is the human session, not an API credential.
  name: web-sign-in
  sources:
  - https://attune.inc/tidegate/docs/organizations
  type: federated
slug: attune-authentication
source_filename: attune-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://attune.inc/tidegate/docs/services\ndocs: https://attune.inc/tidegate/docs/keys\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: Services call Tidegate's HTTP API using an API key passed as a bearer token in the\n    Authorization header (\"Never put an API key in a URL\"). Keys are issued by admins on Settings > Keys.\n  key_prefix: tg_\n  key_roles:\n  - name: spender\n    description: Can reserve and settle spend, and read meters, prices, budgets, and spend reports.\n  - name: manager\n    description: All spender permissions plus define apps, meters, prices, and budgets.\n  key_binding: Each key is fixed at creation to at most one app and exactly one environment (default production).\n  expiry: Keys don't expire automatically; revocation takes effect immediately.\n  rotation: Create a new key, deploy it, then revoke the old one.\n  limitations: API\
  \ keys cannot list, create, or revoke other keys.\n  sources:\n  - openapi/attune-tidegate-openapi.yml\n  - https://attune.inc/tidegate/docs/keys\n- name: mcp-oauth\n  type: oauth2\n  description: The remote MCP server at https://tidegate.attune.inc/mcp uses OAuth sign-in; clients\n    discover the authorization server automatically from the server's 401 challenge. Agent\n    authorizations refresh as they work (each refresh extends access by 30 days) and expire after\n    30 idle days. Not declared in the OpenAPI document; no scope list is published.\n  applies_to: https://tidegate.attune.inc/mcp\n  sources:\n  - https://attune.inc/tidegate/docs/agents\n- name: web-sign-in\n  type: federated\n  description: People sign in to the web app with Google (Gmail or Google Workspace) or GitHub; this is\n    the human session, not an API credential.\n  sources:\n  - https://attune.inc/tidegate/docs/organizations\n"
source_yaml_url: https://artifacts.apis.io/attune/authentication/attune-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- Artificial Intelligence
- Real Estate
- API Spend Management
- Usage-Based Billing
- Budgets
- Open Source
---
