---
anonymous_access: false
api_key_in: []
api_specs:
- filename: uptimepage-dev-openapi-generated.yml
  format: yaml
  label: Uptimepage API
  slug: uptimepage-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimepage-dev/openapi/_ae-authored/uptimepage-dev-openapi-generated.yml
auth_types: []
description: Authentication schemes for Uptimepage API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Uptimepage Authentication
name_suffix: Authentication
oauth_flows: []
overview: Uptimepage declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Uptimepage
provider_slug: uptimepage-dev
scheme_count: 1
schemes:
- evidence: 'API token. An opaque bearer token ( sm_live_… ) presented in the Authorization: Bearer … header.'
  header: Authorization
  location: header
  name: API token
  type: http-bearer
slug: uptimepage-dev-authentication
source_filename: uptimepage-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://uptimepage.dev/docs/authentication
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://uptimepage.dev/docs/authentication\nsources:\n- https://uptimepage.dev/docs/authentication\n- https://uptimepage.dev/changelog/monitor-setup-failed-checks-and-domain-expiry\n- https://uptimepage.dev/changelog/mcp-setup-from-your-ai-client\n- https://uptimepage.dev/docs/getting-started\ndescription: Authentication schemes for Uptimepage API\nschemes:\n- type: http-bearer\n  name: API token\n  evidence: 'API token. An opaque bearer token ( sm_live_… ) presented in the Authorization: Bearer … header.'\n  location: header\n  header: Authorization\ndocs: https://uptimepage.dev/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/uptimepage-dev/authentication/uptimepage-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Monitoring
- Status Pages
- Open Source
---
