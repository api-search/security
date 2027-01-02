---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mailsnail-dev-accounts-api-openapi.yml
  format: yaml
  label: MailSnail Accounts API
  slug: mailsnail-dev-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsnail-dev/openapi/mailsnail-dev-accounts-api-openapi.yml
- filename: mailsnail-dev-letters-api-openapi.yml
  format: yaml
  label: MailSnail Letters API
  slug: mailsnail-dev-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsnail-dev/openapi/mailsnail-dev-letters-api-openapi.yml
- filename: mailsnail-dev-postcards-api-openapi.yml
  format: yaml
  label: MailSnail Postcards API
  slug: mailsnail-dev-postcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsnail-dev/openapi/mailsnail-dev-postcards-api-openapi.yml
- filename: mailsnail-dev-preview-api-openapi.yml
  format: yaml
  label: MailSnail Preview API
  slug: mailsnail-dev-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsnail-dev/openapi/mailsnail-dev-preview-api-openapi.yml
- filename: mailsnail-dev-verify-api-openapi.yml
  format: yaml
  label: MailSnail Verify API
  slug: mailsnail-dev-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsnail-dev/openapi/mailsnail-dev-verify-api-openapi.yml
auth_types: []
description: Authentication methods for MailSnail API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: MailSnail Authentication
name_suffix: Authentication
oauth_flows: []
overview: MailSnail declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: MailSnail
provider_slug: mailsnail-dev
scheme_count: 3
schemes:
- evidence: 'Send it on every request as Authorization: Bearer msk_live_… .'
  header: Authorization
  location: header
  name: API Key
  type: http-bearer
- evidence: How an agent gets in . By a browser sign-in (OAuth) at the managed MCP server.
  name: Browser sign‑in (OAuth)
  type: oauth2
- evidence: 'Auth: none (no account, no sign-in and no API key)'
  name: Guest MCP (no auth)
  type: other
slug: mailsnail-dev-authentication
source_filename: mailsnail-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://mailsnail.dev/developers
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://mailsnail.dev/developers\nsources:\n- https://mailsnail.dev/developers\n- https://mailsnail.dev/setup\ndescription: Authentication methods for MailSnail API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Send it on every request as Authorization: Bearer msk_live_… .'\n  location: header\n  header: Authorization\n- type: oauth2\n  name: Browser sign‑in (OAuth)\n  evidence: How an agent gets in . By a browser sign-in (OAuth) at the managed MCP server.\n- type: other\n  name: Guest MCP (no auth)\n  evidence: 'Auth: none (no account, no sign-in and no API key)'\ndocs: https://mailsnail.dev/developers\n"
source_yaml_url: https://artifacts.apis.io/mailsnail-dev/authentication/mailsnail-dev-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Mail
- Physical
- Automation
---
