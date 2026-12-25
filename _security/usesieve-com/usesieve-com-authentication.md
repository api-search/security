---
anonymous_access: false
api_key_in: []
api_specs:
- filename: usesieve-com-openapi-generated.yml
  format: yaml
  label: sieve API
  slug: sieve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usesieve-com/openapi/_ae-authored/usesieve-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: sieve Authentication
name_suffix: Authentication
oauth_flows: []
overview: sieve declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: sieve
provider_slug: usesieve-com
scheme_count: 1
schemes:
- description: 'Personal API key created in the sieve scrape app under Settings → API keys and sent as "Authorization: Bearer <key>". The key is shown once at creation; the docs say it starts with dc_sk_ (https://usesieve.com/docs/getting-started).'
  format: 'Authorization: Bearer <key>'
  header: Authorization
  in: header
  key_prefix: dc_sk_
  name: bearer
  provisioning: self-serve (free account at scrape.usesieve.com)
  scheme: bearer
  type: http
slug: usesieve-com-authentication
source_filename: usesieve-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://usesieve.com/docs/api-reference\ndocs: https://usesieve.com/docs/api-reference\nname: sieve authentication\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <key>'\n  key_prefix: dc_sk_\n  description: >-\n    Personal API key created in the sieve scrape app under Settings → API keys and sent\n    as \"Authorization: Bearer <key>\". The key is shown once at creation; the docs say it starts with\n    dc_sk_ (https://usesieve.com/docs/getting-started).\n  provisioning: self-serve (free account at scrape.usesieve.com)\noauth2: false\nnotes: No OAuth, scopes or per-key permissions are documented. The Excel add-in signs in separately\n  against the legacy app at app.usesieve.com with account credentials (https://usesieve.com/docs/excel-add-in).\n"
source_yaml_url: https://artifacts.apis.io/usesieve-com/authentication/usesieve-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Data Extraction
- Web Scraping
- Document Processing
- Artificial Intelligence
- Monitoring
- Financial Data
- Y Combinator
---
