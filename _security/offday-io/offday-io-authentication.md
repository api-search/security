---
anonymous_access: true
api_key_in: []
api_specs:
- filename: offday-io-openapi-generated.yml
  format: yaml
  label: OffDay Partner API
  slug: offday-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offday-io/openapi/_ae-authored/offday-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: OffDay Authentication
name_suffix: Authentication
oauth_flows: []
overview: OffDay declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: OffDay
provider_slug: offday-io
scheme_count: 3
schemes:
- api: OffDay Partner API
  format: 'Authorization: Bearer odk_live_...'
  header: Authorization
  key_prefixes:
    live: odk_live_
    test: odk_test_
  note: Every call except /openapi.json needs the key. Keys are issued by OffDay after partner terms are agreed; test key first, live key after the go-live checklist.
  scheme: bearer
  type: http
- api: OffDay Partner API
  in: header
  name: X-API-Key
  note: Alternative header carrying the same partner key.
  type: apiKey
- api: Offday Places MCP Server
  note: Public, read-only Streamable HTTP MCP server, no sign-in (https://places.offday.io/developers); initialize and tools/list answered 200 anonymously on 2026-12-25.
  type: none
slug: offday-io-authentication
source_filename: offday-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://offday.io/developers/authentication\ndocs: https://offday.io/developers/authentication\nname: OffDay authentication\nschemes:\n- api: OffDay Partner API\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer odk_live_...'\n  key_prefixes:\n    test: odk_test_\n    live: odk_live_\n  note: Every call except /openapi.json needs the key. Keys are issued by OffDay after partner terms are agreed; test key first, live key after the go-live checklist.\n- api: OffDay Partner API\n  type: apiKey\n  in: header\n  name: X-API-Key\n  note: Alternative header carrying the same partner key.\n- api: Offday Places MCP Server\n  type: none\n  note: Public, read-only Streamable HTTP MCP server, no sign-in (https://places.offday.io/developers); initialize and tools/list answered 200 anonymously on 2026-12-25.\nenvironments:\n  mode_header: X-OffDay-Mode\n  test: Real catalogue, prices and availability;\
  \ bookings simulated, nothing reserved, charged or sent to a host; voucher codes start with TEST-.\n  live: Real bookings; a confirmed booking is a sale OffDay invoices the partner for.\nkey_management:\n- Call the API from servers only; never put a key in a browser, mobile app or public repository.\n- OffDay stores only a hash of each key and cannot show it again; a lost key is replaced and the old one revoked.\n- Several keys can be held at once so keys can be rotated without downtime.\n"
source_yaml_url: https://artifacts.apis.io/offday-io/authentication/offday-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Travel
- Experience
- Booking
- Tours and Activities
- Travel Guide
- MCP
- Marketplace
---
