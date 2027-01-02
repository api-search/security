---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Trustle Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trustle declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Trustle
provider_slug: trustle
scheme_count: 1
schemes:
- applies_to: OTLP logs endpoint (Claude Code / Claude Cowork activity telemetry)
  format: Authorization=Bearer <key>
  header: Authorization
  in: header
  issuance: Created by an org admin in Trustle; "you see the key only once. If you lose it, click Rotate Key to get a new one."
  name: telemetryKey
  scheme: bearer
  scope: organization (the key tells Trustle which organization the events belong to)
  type: http
slug: trustle-authentication
source_filename: trustle-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.trustle.com/guides/claude-code-activity/\ndocs: https://docs.trustle.com/guides/claude-code-activity/\nnote: >-\n  Trustle publishes no REST API reference (\"Release notes and API reference will follow.\" -- https://docs.trustle.com/reference/).\n  The only documented machine-ingest surface is the OpenTelemetry (OTLP http/json) logs endpoint that receives Claude Code tool-call\n  events. It authenticates with an organization telemetry key created in the Trustle console and sent as a bearer token.\nschemes:\n- name: telemetryKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Authorization=Bearer <key>\n  applies_to: OTLP logs endpoint (Claude Code / Claude Cowork activity telemetry)\n  issuance: Created by an org admin in Trustle; \"you see the key only once. If you lose it, click Rotate Key to get a new one.\"\n  scope: organization (the key tells Trustle which organization the\
  \ events belong to)\n"
source_yaml_url: https://artifacts.apis.io/trustle/authentication/trustle-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Identity Security
- Identity and Access Management
- Just-In-Time Access
- CIEM
- Identity Governance
- AI Agents
- Cloud Security
---
