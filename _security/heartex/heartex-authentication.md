---
anonymous_access: false
api_key_in: []
api_specs:
- filename: heartex-openapi-generated.yml
  format: yaml
  label: Heartex API
  slug: heartex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heartex/openapi/_ae-authored/heartex-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Heartex Authentication
name_suffix: Authentication
oauth_flows: []
overview: Heartex declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Heartex
provider_slug: heartex
scheme_count: 2
schemes:
- evidence: 'Use this access token by including it in your API requests via the Authorization: Bearer header.'
  header: Authorization
  how_to_obtain: Generate a short‑lived access token by POSTing your personal access token to <your‑label‑studio‑url>/api/token/refresh.
  location: header
  name: Personal Access Token
  type: http-bearer
- evidence: 'Use this access token by including it in your API requests via the Authorization: Token header (this is different than the Authorization: Bearer header used with personal access tokens).'
  header: Authorization
  how_to_obtain: Create a legacy token in the Account & Settings page under Access Tokens.
  location: header
  name: Legacy Token
  type: http-bearer
slug: heartex-authentication
source_filename: heartex-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.humansignal.com/guide/prompts_keys
source_yaml: "generated: '2026-12-03'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.humansignal.com/guide/prompts_keys\nsources:\n- https://docs.humansignal.com/guide/prompts_keys\n- https://docs.humansignal.com/guide/access_tokens\n- https://docs.humansignal.com/guide/admin_auth\n- https://docs.humansignal.com/guide/auth_ldap\nschemes:\n- type: http-bearer\n  name: Personal Access Token\n  evidence: 'Use this access token by including it in your API requests via the Authorization: Bearer header.'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a short‑lived access token by POSTing your personal access token to <your‑label‑studio‑url>/api/token/refresh.\n- type: http-bearer\n  name: Legacy Token\n  evidence: 'Use this access token by including it in your API requests via the Authorization: Token header (this is different than the Authorization:\n    Bearer header used with personal access tokens).'\n  location: header\n  header:\
  \ Authorization\n  how_to_obtain: Create a legacy token in the Account & Settings page under Access Tokens.\ndocs: https://docs.humansignal.com/guide/prompts_keys\n"
source_yaml_url: https://artifacts.apis.io/heartex/authentication/heartex-authentication.yml
summary_line: 2 schemes
tags:
- Company
---
