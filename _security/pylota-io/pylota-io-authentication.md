---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pylota-io-agent-tools-api-openapi.yml
  format: yaml
  label: Slotlock Agent tools API
  slug: pylota-io-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pylota-io/openapi/pylota-io-agent-tools-api-openapi.yml
- filename: pylota-io-application-api-openapi.yml
  format: yaml
  label: Slotlock Application API
  slug: pylota-io-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pylota-io/openapi/pylota-io-application-api-openapi.yml
- filename: pylota-io-partner-api-openapi.yml
  format: yaml
  label: Slotlock Partner API
  slug: pylota-io-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pylota-io/openapi/pylota-io-partner-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Slotlock Authentication
name_suffix: Authentication
oauth_flows: []
overview: Slotlock secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Slotlock
provider_slug: pylota-io
scheme_count: 1
schemes:
- description: A Slotlock API key (`slk_…`, or `slk_test_…` for a test environment), a partner key (`slk_partner_…`; with a `Slotlock-Account` field naming one of its accounts, where its contract allows, it acts as that account) or the server token. `x-slotlock-scope` on each operation names the scope it needs.
  name: bearer
  scheme: bearer
  sources:
  - openapi/pylota-io-openapi.yml
  type: http
slug: pylota-io-authentication
source_filename: pylota-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://slotlock.pylota.io/docs/keys/\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A Slotlock API key (`slk_…`, or `slk_test_…` for a test environment), a partner key (`slk_partner_…`;\n    with a `Slotlock-Account` field naming one of its accounts, where its contract allows, it acts as\n    that account) or the server token. `x-slotlock-scope` on each operation names the scope it needs.\n  sources:\n  - openapi/pylota-io-openapi.yml\ndocs: https://slotlock.pylota.io/docs/keys/\ndocs_additional:\n- https://slotlock.pylota.io/docs/api/\nkey_prefixes:\n  live: slk_\n  test: slk_test_\n  partner: slk_partner_\nscopes:\n- name: read\n  allows: Listing resources, free/busy, the next free slot, reading events\n- name: write\n  allows: Creating, changing and cancelling events\n- name: admin\n  allows: 'The application API: resources, hours, holds, reservations, the tenant'\n\
  - name: partner\n  allows: The partner API under /v1/partner only\nkey_management:\n  issued_via: Slotlock Cloud dashboard (https://app.slotlock.pylota.io/dashboard) or `slotlock key create`\n    when self-hosted\n  storage: shown once; only its SHA-256 kept\n  expiry: 1 to 3,650 days optional; otherwise never expires\n  rotation: slotlock key rotate <id>\n  revocation: slotlock key revoke <id> stops working on its next request\n  checksum: last six characters are a checksum for secret scanners\n  limit: 100 active keys per tenant (self-host default); hosted per plan\n  restrictions: --locations, --groups, --max-holds, --max-held-hours, --requests-per-minute, --requires-approval\ndashboard_sign_in: GitHub sign-in for Slotlock Cloud\n"
source_yaml_url: https://artifacts.apis.io/pylota-io/authentication/pylota-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Booking
- Scheduling
- Calendar
- AI Agents
- MCP
- A2A
- Open Source
---
