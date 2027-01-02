---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cykanner-io-openapi-generated.yml
  format: yaml
  label: Cykanner Breach Monitoring API
  slug: cykanner-breach-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cykanner-io/openapi/_ae-authored/cykanner-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Cykanner Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cykanner declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Cykanner
provider_slug: cykanner-io
scheme_count: 2
schemes:
- applies_to:
  - https://cykanner.io/api/v1
  - https://cykanner.io/mcp
  description: Organization API key sent as a bearer token on every request; authenticates as the organization, not a user.
  expiry: Keys expire 90 days after creation
  format: cyk_live_<id>_<secret>
  header: Authorization
  in: header
  issuance: Dashboard → Settings → API Keys; creation requires confirming an emailed link; the full key is shown exactly once.
  name: bearerApiKey
  revocation: revocation takes effect on the very next request (no caching)
  scheme: bearer
  scopes: There are no scopes in v1
  type: http
- description: A request without an Authorization header can use a valid session cookie from a signed-in browser tab; if the header is present it is authoritative.
  in: cookie
  name: sessionCookie
  type: apiKey
slug: cykanner-io-authentication
source_filename: cykanner-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://cykanner.io/docs/api\ndocs: https://cykanner.io/docs/api\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: cyk_live_<id>_<secret>\n  description: Organization API key sent as a bearer token on every request; authenticates as the organization, not a user.\n  issuance: Dashboard → Settings → API Keys; creation requires confirming an emailed link; the full key is shown exactly once.\n  expiry: Keys expire 90 days after creation\n  revocation: revocation takes effect on the very next request (no caching)\n  scopes: There are no scopes in v1\n  applies_to:\n  - https://cykanner.io/api/v1\n  - https://cykanner.io/mcp\n- name: sessionCookie\n  type: apiKey\n  in: cookie\n  description: A request without an Authorization header can use a valid session cookie from a signed-in browser tab; if the header is present it is authoritative.\noauth2: false\n"
source_yaml_url: https://artifacts.apis.io/cykanner-io/authentication/cykanner-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Data Breach Monitoring
- Security
- Credential Exposure
- Email Monitoring
- MCP
- Webhook
- Cybersecurity
---
