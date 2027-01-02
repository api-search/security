---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pathrail-io-openapi-generated.yml
  format: yaml
  label: Pathrail API
  slug: pathrail-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pathrail-io/openapi/_ae-authored/pathrail-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pathrail Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pathrail declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pathrail
provider_slug: pathrail-io
scheme_count: 1
schemes:
- applies_to:
  - https://pathrail.io/api/v1
  - https://pathrail.io/api/mcp
  description: Authenticate with an API key as a bearer token. Read keys can call the reports; write keys can send events; full keys do both.
  format: Bearer sk_pr_...
  header: Authorization
  in: header
  issued_at: Account page (Settings, API keys)
  key_prefix: sk_pr_
  key_types:
  - grants: reports, listings and MCP read tools
    type: read
  - grants: send events, identify, A/B assignments, annotations
    type: write
  - grants: both, plus creating/editing/deleting goals, funnels, alerts and links
    type: full
  name: bearer
  scheme: bearer
  type: http
slug: pathrail-io-authentication
source_filename: pathrail-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Pathrail authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://pathrail.io/docs/api\ndocs: https://pathrail.io/docs/api\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer sk_pr_...\n  description: Authenticate with an API key as a bearer token. Read keys can call the reports; write keys can send events; full keys do both.\n  key_prefix: sk_pr_\n  key_types:\n  - type: read\n    grants: reports, listings and MCP read tools\n  - type: write\n    grants: send events, identify, A/B assignments, annotations\n  - type: full\n    grants: both, plus creating/editing/deleting goals, funnels, alerts and links\n  issued_at: Account page (Settings, API keys)\n  applies_to:\n  - https://pathrail.io/api/v1\n  - https://pathrail.io/api/mcp\nmulti_site: If a key reaches more than one site, pass site_id.\noauth:\n  supported: false\n  note: ChatGPT's connectors sign in with OAuth, and Pathrail's MCP server\
  \ takes an API key (pathrail.io/docs/ai-assistants).\ndashboard_login: Dashboard sign-in redirects to accounts.getrailhq.com (Railhq SSO, OIDC); not an API auth scheme.\n"
source_yaml_url: https://artifacts.apis.io/pathrail-io/authentication/pathrail-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Analytics
- Web Analytics
- Revenue Attribution
- Marketing
- MCP
- AI Visibility
- Bot Detection
---
