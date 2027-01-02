---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ATALANA Authentication
name_suffix: Authentication
oauth_flows: []
overview: ATALANA declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ATALANA
provider_slug: atalana-io
scheme_count: 1
schemes:
- applies_to: https://mcp.atalana.io/mcp
  header: Authorization
  in: header
  key_lifecycle: Up to three active keys; when you create a key you choose how long it lasts (1 month, 3 months, 6 months, 1 year, or no end date) and whether assistants may use it to manage your alerts (Terms of Service 6A.3).
  key_storage: The key record stores a SHA-256 hash and a prefix; a key is shown only once (Privacy Policy).
  name: personalKey
  observed:
    status: 401
    url: https://mcp.atalana.io/mcp
    www_authenticate: Bearer error="invalid_token", error_description="Authentication required"
  provisioning: A signed-in user creates it at Account, AI assistant keys, and copies the ready setup for Claude Code or Cursor.
  scheme: bearer
  type: http
slug: atalana-io-authentication
source_filename: atalana-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://atalana.io/llms.txt\ndocs: https://atalana.io/pricing/\nsummary: The ATALANA MCP server takes a personal key in the Authorization header as a Bearer token. Keys are created by a signed-in user at Account, AI assistant keys; OAuth sign-in through Claude.ai is not available yet.\nschemes:\n- name: personalKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: https://mcp.atalana.io/mcp\n  provisioning: A signed-in user creates it at Account, AI assistant keys, and copies the ready setup for Claude Code or Cursor.\n  key_lifecycle: Up to three active keys; when you create a key you choose how long it lasts (1 month, 3 months, 6 months, 1 year, or no end date) and whether assistants may use it to manage your alerts (Terms of Service 6A.3).\n  key_storage: The key record stores a SHA-256 hash and a prefix; a key is shown only once (Privacy Policy).\n  observed:\n    url: https://mcp.atalana.io/mcp\n\
  \    status: 401\n    www_authenticate: Bearer error=\"invalid_token\", error_description=\"Authentication required\"\n"
source_yaml_url: https://artifacts.apis.io/atalana-io/authentication/atalana-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Cryptocurrency
- Futures
- Market Data
- Trading Analytics
- MCP
- Alerts
---
