---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Suplias Authentication
name_suffix: Authentication
oauth_flows: []
overview: Suplias declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Suplias
provider_slug: suplias
scheme_count: 1
schemes:
- description: 'Samples send "Authorization: Bearer $THREESIXTY_SECRET_KEY".'
  guidance:
  - Keep credentials on trusted server-side systems.
  - Scope each credential to the minimum product access required.
  - Separate test and production environments and configuration.
  - Rotate credentials deliberately and revoke unused access.
  - Store secrets in managed secure storage, not source code or client apps.
  in: header
  name: Authorization
  scheme: bearer
  type: http
slug: suplias-authentication
source_filename: suplias-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://360credit.here/developers\ndocs: https://360credit.here/developers\napi: 360credit\nnote: Read from the 360credit developer page. Its code samples target the placeholder host api.360credit.example, so no production base URL is published; the scheme and credential guidance below are what the page states.\nschemes:\n- type: http\n  scheme: bearer\n  name: Authorization\n  in: header\n  description: 'Samples send \"Authorization: Bearer $THREESIXTY_SECRET_KEY\".'\n  guidance:\n  - Keep credentials on trusted server-side systems.\n  - Scope each credential to the minimum product access required.\n  - Separate test and production environments and configuration.\n  - Rotate credentials deliberately and revoke unused access.\n  - Store secrets in managed secure storage, not source code or client apps.\n"
source_yaml_url: https://artifacts.apis.io/suplias/authentication/suplias-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Africa
- Nigeria
- Fintech
- B2B Commerce
- Credit
- Lending
- Payments
- Supply Chain
---
