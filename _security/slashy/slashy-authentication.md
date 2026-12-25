---
anonymous_access: false
api_key_in: []
api_specs:
- filename: slashy-account-api-openapi.yml
  format: yaml
  label: Slashy Account API
  slug: slashy-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-account-api-openapi.yml
- filename: slashy-analytics-api-openapi.yml
  format: yaml
  label: Slashy Analytics API
  slug: slashy-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-analytics-api-openapi.yml
- filename: slashy-calendar-api-openapi.yml
  format: yaml
  label: Slashy Calendar API
  slug: slashy-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-calendar-api-openapi.yml
- filename: slashy-directory-api-openapi.yml
  format: yaml
  label: Slashy Directory API
  slug: slashy-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-directory-api-openapi.yml
- filename: slashy-exports-api-openapi.yml
  format: yaml
  label: Slashy Exports API
  slug: slashy-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-exports-api-openapi.yml
- filename: slashy-mail-api-openapi.yml
  format: yaml
  label: Slashy Mail API
  slug: slashy-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-mail-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Slashy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Slashy secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Slashy
provider_slug: slashy
scheme_count: 2
schemes:
- bearerFormat: slsh_live_<id>_<secret>
  description: '`Authorization: Bearer slsh_live_<id>_<secret>`. Server-to-server only.'
  key_prefix: slsh_live_
  name: bearerAuth
  restrictions:
  - Requests carrying a browser Origin header are refused (403 browser_not_allowed)
  - Per-key IP restriction (403 ip_not_allowed)
  - A key reads at most what the admin who created it can read
  - Keys carry scopes and an expiry (see /v1/me)
  scheme: bearer
  scopes: scopes/slashy-scopes.yml
  sources:
  - openapi/slashy-openapi.yml
  type: http
- description: Use https://mcp.slashy.com/mcp exactly, with OAuth authentication. Reconnecting starts a new browser OAuth flow that issues a fresh token; clients register their callback (dynamic client registration implied by "re-registers with its current callback").
  name: mcp-oauth
  sources:
  - https://help.slashy.com/how-to-guides/slashy-mcp-troubleshooting.md
  surface: MCP server https://mcp.slashy.com/mcp
  type: oauth2
slug: slashy-authentication
source_filename: slashy-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://help.slashy.com/how-to-guides/slashy-mcp-troubleshooting.md\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: slsh_live_<id>_<secret>\n  description: '`Authorization: Bearer slsh_live_<id>_<secret>`. Server-to-server only.'\n  sources:\n  - openapi/slashy-openapi.yml\n  key_prefix: slsh_live_\n  restrictions:\n  - Requests carrying a browser Origin header are refused (403 browser_not_allowed)\n  - Per-key IP restriction (403 ip_not_allowed)\n  - A key reads at most what the admin who created it can read\n  - Keys carry scopes and an expiry (see /v1/me)\n  scopes: scopes/slashy-scopes.yml\n- name: mcp-oauth\n  type: oauth2\n  surface: MCP server https://mcp.slashy.com/mcp\n  description: Use https://mcp.slashy.com/mcp exactly, with OAuth authentication. Reconnecting starts a new browser OAuth flow that issues a fresh token; clients register their\
  \ callback (dynamic client registration implied by \"re-registers with its current callback\").\n  sources:\n  - https://help.slashy.com/how-to-guides/slashy-mcp-troubleshooting.md\ndocs: https://help.slashy.com/how-to-guides/slashy-mcp-troubleshooting.md\nsso:\n  note: Enterprise SSO for the app is set up with WorkOS (Okta, Azure AD, Google Workspace SSO, and others).\n  source: https://help.slashy.com/getting-started/enterprise-sso.md\nrelated_docs:\n- https://api.slashy.com/v1/openapi.json\n- https://help.slashy.com/getting-started/enterprise-sso.md\n"
source_yaml_url: https://artifacts.apis.io/slashy/authentication/slashy-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Email
- Artificial Intelligence
- Productivity
- Calendar
- Scheduling
- Model Context Protocol
- Y Combinator
---
