---
anonymous_access: true
api_key_in: []
api_specs:
- filename: openapi.json
  format: json
  label: Old Commune Lookup API
  slug: old-commune-lookup-api
  spec_type: OpenAPI
  url: https://dorabot.io/dia-chi/sap-nhap/du-lieu/v1/openapi.json
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Dorabot Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dorabot declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Dorabot
provider_slug: dorabot-io
scheme_count: 2
schemes:
- applies_to:
  - https://dorabot.io/dia-chi/api/v1/doi.php
  - https://dorabot.io/dia-chi/mcp
  evidence: 'curl -X POST https://dorabot.io/dia-chi/api/v1/doi.php -H "Authorization: Bearer dk_KHOA_CUA_BAN"'
  in: header
  key_prefix: dk_
  name: Authorization
  required: false
  scheme: bearer
  type: http
- applies_to:
  - https://dorabot.io/lich-am/api/ngay-le.php
  - https://dorabot.io/dia-chi/sap-nhap/api/v1/tra-cuu
  - https://dorabot.io/api/vietqr/
  - https://dorabot.io/lich-am/mcp
  evidence: llms.txt states the holiday API is "miễn phí, không khoá" and the VietQR API "không cần key".
  type: none
slug: dorabot-io-authentication
source_filename: dorabot-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://github.com/Dorabot-io/sap-nhap-2025\ndocs: https://dorabot.io/dia-chi/nha-phat-trien/\nsummary: >-\n  Most surfaces are anonymous. The address-conversion REST API and MCP server accept an OPTIONAL bearer API key\n  prefixed dk_ (free, obtained by signing in with Google on the developer page) that raises the daily quota.\n  The holiday API, old-commune lookup API and VietQR API are documented as needing no key.\nschemes:\n- type: http\n  scheme: bearer\n  name: Authorization\n  in: header\n  required: false\n  key_prefix: dk_\n  applies_to:\n  - https://dorabot.io/dia-chi/api/v1/doi.php\n  - https://dorabot.io/dia-chi/mcp\n  evidence: 'curl -X POST https://dorabot.io/dia-chi/api/v1/doi.php -H \"Authorization: Bearer dk_KHOA_CUA_BAN\"'\n- type: none\n  applies_to:\n  - https://dorabot.io/lich-am/api/ngay-le.php\n  - https://dorabot.io/dia-chi/sap-nhap/api/v1/tra-cuu\n  - https://dorabot.io/api/vietqr/\n  - https://dorabot.io/lich-am/mcp\n\
  \  evidence: llms.txt states the holiday API is \"miễn phí, không khoá\" and the VietQR API \"không cần key\".\n"
source_yaml_url: https://artifacts.apis.io/dorabot-io/authentication/dorabot-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Addresses
- Geocoding
- Vietnam
- Holidays
- Calendar
- QR Codes
- Payments
- Open Data
- MCP
- Education
---
