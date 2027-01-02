---
anonymous_access: false
api_key_in: []
api_specs:
- filename: missinglinkz-io-openapi-generated.yml
  format: yaml
  label: MissingLinkz REST API
  slug: missinglinkz-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missinglinkz-io/openapi/_ae-authored/missinglinkz-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MissingLinkz Authentication
name_suffix: Authentication
oauth_flows: []
overview: MissingLinkz declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MissingLinkz
provider_slug: missinglinkz-io
scheme_count: 1
schemes:
- format: Bearer mlz_live_<key>
  header: Authorization
  in: header
  key_prefix: mlz_live_
  name: bearer
  obtain: mlz auth register --email <email> (CLI) or POST /v1/auth/register with { email }; key shown once and stored only as a hash
  scheme: bearer
  type: http
  unauthenticated_operations:
  - GET /v1/reports/:id (public)
  - GET /r/:id (public HTML report)
slug: missinglinkz-io-authentication
source_filename: missinglinkz-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://missinglinkz.io/blog/campaign-link-validation-rest-api/ (Authentication section); https://unpkg.com/missinglinkz@1.1.7/README.md\ndocs: https://missinglinkz.io/blog/campaign-link-validation-rest-api/\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer mlz_live_<key>\n  key_prefix: mlz_live_\n  obtain: mlz auth register --email <email> (CLI) or POST /v1/auth/register with { email }; key shown once and stored only as a hash\n  unauthenticated_operations:\n  - GET /v1/reports/:id (public)\n  - GET /r/:id (public HTML report)\nnote: A missing or invalid key returns HTTP 401 with code AUTH_MISSING or AUTH_INVALID_KEY. New free accounts get a reduced 50 links/month quota until email verification when an email provider is configured. No OAuth.\n"
source_yaml_url: https://artifacts.apis.io/missinglinkz-io/authentication/missinglinkz-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Marketing
- UTM
- Link Validation
- Campaigns
- Open Graph
- MCP
- CLI
- AI Agents
---
