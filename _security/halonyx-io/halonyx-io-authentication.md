---
anonymous_access: false
api_key_in: []
api_specs:
- filename: halonyx-io-openapi-generated.yml
  format: yaml
  label: dethrottled HTTP API
  slug: dethrottled-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halonyx-io/openapi/_ae-authored/halonyx-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Halonyx Authentication
name_suffix: Authentication
oauth_flows: []
overview: Halonyx declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Halonyx
provider_slug: halonyx-io
scheme_count: 1
schemes:
- errors:
    '401': missing or invalid credentials
    '403': insufficient scope
  header: Authorization
  in: header
  name: bearer
  onboarding: 'Access by request: contact Halonyx and describe what you want to test (no self-serve signup).'
  scheme: bearer
  scopes:
  - web
  - drive
  - corpus
  type: http
slug: halonyx-io-authentication
source_filename: halonyx-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://halonyx.io/dethrottled/; https://github.com/halonyx-io/dethrottled/blob/main/docs/PUBLIC-ACCESS.md\ndocs: https://github.com/halonyx-io/dethrottled/blob/main/docs/PUBLIC-ACCESS.md\nsummary: 'Hosted evaluation gateway (api.halonyx.io): HTTP bearer token issued on request, one token for REST and MCP, scoped to web, drive and corpus. GET /health is public. The self-hosted raw API is unauthenticated and meant to stay private behind the REST/MCP adapters.'\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  scopes:\n  - web\n  - drive\n  - corpus\n  onboarding: 'Access by request: contact Halonyx and describe what you want to test (no self-serve signup).'\n  errors:\n    '401': missing or invalid credentials\n    '403': insufficient scope\n"
source_yaml_url: https://artifacts.apis.io/halonyx-io/authentication/halonyx-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- Web Search
- Web Scraping
- MCP
- Open Source
- Self-Hosted
- Browser Automation
- Research
---
