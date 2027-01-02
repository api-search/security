---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Intripp Authentication
name_suffix: Authentication
oauth_flows: []
overview: Intripp declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Intripp
provider_slug: intripp-io
scheme_count: 2
schemes:
- applies_to: public MCP tools
  name: anonymous
  type: none
- applies_to: account MCP tools
  expiry: 90 days
  header: Authorization
  in: header
  key_prefix: itp_
  name: personalKey
  note: 'Per https://intripp.io/mcp: "The key can do only this, expires after 90 days and you can remove it any time." and "Your personal key never works for payments, account deletion or key management."'
  obtain: https://intripp.io/connect
  scheme: bearer
  type: http
slug: intripp-io-authentication
source_filename: intripp-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://intripp.io/mcp\n- https://registry.modelcontextprotocol.io/v0/servers?search=intripp\ndocs: https://intripp.io/connect\nsummary: 'Public MCP tools are anonymous. An optional personal key, sent as Authorization: Bearer itp_..., unlocks account\n  tools (price alerts, saved trips, plan usage).'\nschemes:\n- name: anonymous\n  type: none\n  applies_to: public MCP tools\n- name: personalKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  key_prefix: itp_\n  obtain: https://intripp.io/connect\n  expiry: 90 days\n  applies_to: account MCP tools\n  note: 'Per https://intripp.io/mcp: \"The key can do only this, expires after 90 days and you can remove it any time.\" and\n    \"Your personal key never works for payments, account deletion or key management.\"'\n"
source_yaml_url: https://artifacts.apis.io/intripp-io/authentication/intripp-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Travel
- Flights
- Price Alerts
- City Guides
- MCP
- Trip Planning
---
