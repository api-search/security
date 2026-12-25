---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: OTPBox Authentication
name_suffix: Authentication
oauth_flows: []
overview: OTPBox declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: OTPBox
provider_slug: otpbox-io
scheme_count: 1
schemes:
- description: Every authenticated /api/v1 request and the remote MCP server (https://otpbox.io/mcp) use the same API key as a bearer token. Inbox create responses also return a per-inbox token usable as a bearer for that inbox.
  format: 'Authorization: Bearer <your-key>'
  header: Authorization
  in: header
  name: bearerKey
  scheme: bearer
  type: http
slug: otpbox-io-authentication
source_filename: otpbox-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://otpbox.io/docs\ndocs: https://otpbox.io/docs\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <your-key>'\n  description: Every authenticated /api/v1 request and the remote MCP server (https://otpbox.io/mcp) use the same API key as a bearer token. Inbox create responses also return a per-inbox token usable as a bearer for that inbox.\nkey_types:\n- name: personal free key\n  how: Minted without an account from the docs (no auth; 5/day/IP); 200 requests/month; can use every scope.\n- name: sandbox key\n  how: Minted the same way; inboxes receive a deterministic fake code email, never real mail.\n- name: organization project key\n  how: Created in the organization dashboard with optional scopes, key type, label, IP allowlist, agent and expiry; supports rotation with a grace period of 0-1440 minutes.\n- name: inbox token\n  how: Returned\
  \ once by POST /api/v1/inboxes, batch and identity creation; bearer for that single inbox.\nerrors:\n- {status: 401, code: missing_key}\n- {status: 401, code: invalid_key}\n- {status: 401, code: key_expired}\n- {status: 402, code: license_inactive}\n- {status: 403, code: insufficient_scope}\nnon_interactive: true\nnote: No OpenAPI is published, so this profile is read from the docs Authentication, Key scopes and MCP sections. MCP connect and tools/list work without a key per the docs; every tool call needs one.\n"
source_yaml_url: https://artifacts.apis.io/otpbox-io/authentication/otpbox-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Email
- Temporary Email
- OTP
- Testing
- AI Agents
- MCP
- QA Automation
---
