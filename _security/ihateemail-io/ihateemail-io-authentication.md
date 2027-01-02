---
anonymous_access: true
api_key_in: []
api_specs:
- filename: ihateemail-io-openapi-generated.yml
  format: yaml
  label: ihateemail.io API
  slug: ihateemail-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ihateemail-io/openapi/_ae-authored/ihateemail-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ihateemail.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: ihateemail.io declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: ihateemail.io
provider_slug: ihateemail-io
scheme_count: 3
schemes:
- format: 'Authorization: Bearer ihe_your_key'
  header: Authorization
  in: header
  name: bearer
  optional_for: all other endpoints
  required_for:
  - POST /api/bulk
  scheme: bearer
  type: http
- header: X-API-Key
  in: header
  name: apiKeyHeader
  note: 'Docs: "an X-API-Key header works too".'
  type: apiKey
- name: anonymous
  note: Most endpoints work without a key, limited to 30 requests every ten minutes from one IP address.
  type: none
slug: ihateemail-io-authentication
source_filename: ihateemail-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://ihateemail.io/docs/api#auth\ndocs: https://ihateemail.io/docs/api#auth\nsummary: Most endpoints and the MCP server work without a key (anonymous, IP rate-limited). An API key (prefix ihe_)\n  raises the limit and is required for POST /api/bulk. Keys are created on the API keys page after signing up with\n  an email address; five keys per account.\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer ihe_your_key'\n  required_for:\n  - POST /api/bulk\n  optional_for: all other endpoints\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  header: X-API-Key\n  note: 'Docs: \"an X-API-Key header works too\".'\n- name: anonymous\n  type: none\n  note: Most endpoints work without a key, limited to 30 requests every ten minutes from one IP address.\nkey_prefix: ihe_\nkeys_per_account: 5\nsignup: https://ihateemail.io/signup\n"
source_yaml_url: https://artifacts.apis.io/ihateemail-io/authentication/ihateemail-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Email
- Email Deliverability
- DMARC
- SPF
- DKIM
- DNS
- MCP
---
