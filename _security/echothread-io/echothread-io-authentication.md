---
anonymous_access: false
api_key_in: []
api_specs:
- filename: echothread-io-openapi-generated.yml
  format: yaml
  label: EchoThread Public API
  slug: echothread-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echothread-io/openapi/_ae-authored/echothread-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: EchoThread Authentication
name_suffix: Authentication
oauth_flows: []
overview: EchoThread declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: EchoThread
provider_slug: echothread-io
scheme_count: 1
schemes:
- expiry: 'optional: 30 days, 90 days, or 1 year'
  format: 'Authorization: Bearer et_...'
  header: Authorization
  in: header
  issuance: self-serve in the dashboard (Account -> API Tokens); shown once
  name: bearerToken
  non_interactive: true
  revocation: immediate, from Account -> API Tokens
  scheme: bearer
  scoped: true
  scopes:
  - read
  - moderate
  - reply
  - delete
  token_prefix: et_
  type: http
slug: echothread-io-authentication
source_filename: echothread-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://echothread.io/docs/api/\ndocs: https://echothread.io/docs/api/#authentication\nschemes:\n- name: bearerToken\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer et_...'\n  token_prefix: et_\n  scoped: true\n  scopes:\n  - read\n  - moderate\n  - reply\n  - delete\n  expiry: 'optional: 30 days, 90 days, or 1 year'\n  revocation: immediate, from Account -> API Tokens\n  issuance: self-serve in the dashboard (Account -> API Tokens); shown once\n  non_interactive: true\nother:\n- surface: webhooks\n  mechanism: HMAC-SHA256 signature in X-EchoThread-Signature (t=<unix>,v1=<hex>)\n  docs: https://echothread.io/docs/webhooks/\n- surface: reader single sign-on\n  mechanism: shared-secret HMAC-signed {id, email, name, avatar} payload, 5-minute window\n  docs: https://echothread.io/docs/sso/\nnote: The public API is a separate credential space from the dashboard session. A\
  \ Hobby account may hold up to 2 read-only tokens.\n"
source_yaml_url: https://artifacts.apis.io/echothread-io/authentication/echothread-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Comments
- Comment System
- Moderation
- Spam Filtering
- Webhook
- MCP
- Publishing
---
