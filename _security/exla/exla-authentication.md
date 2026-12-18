---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Exla Authentication
name_suffix: Authentication
oauth_flows: []
overview: Exla declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Exla
provider_slug: exla
scheme_count: 2
schemes:
- applies_to: Libra Logs OTLP ingest (/v1/logs, /v1/traces)
  description: Standard OTLP over HTTP "authenticated with a Bearer write key"; the installer (npx libra-logs) creates the key after browser approval, and the endpoint can also be copied from Settings.
  evidence: https://libra.exla.ai/opentelemetry-logs
  header: Authorization
  in: header
  name: libra-write-key
  scheme: bearer
  type: http
- applies_to: Libra Logs MCP server (https://libra.exla.ai/logs/api/mcp)
  description: A scoped read-only API key that you can revoke anytime from Settings; registered in the user-level MCP configuration, never in a repository file.
  evidence: https://libra.exla.ai/mcp-server-for-logs
  header: Authorization
  in: header
  name: libra-read-only-mcp-key
  scheme: bearer
  type: http
slug: exla-authentication
source_filename: exla-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://libra.exla.ai/opentelemetry-logs\ndocs: https://libra.exla.ai/setup\nschemes:\n- name: libra-write-key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: Libra Logs OTLP ingest (/v1/logs, /v1/traces)\n  description: Standard OTLP over HTTP \"authenticated with a Bearer write key\"; the installer (npx libra-logs) creates the key after browser approval, and the endpoint can also be copied from Settings.\n  evidence: https://libra.exla.ai/opentelemetry-logs\n- name: libra-read-only-mcp-key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: Libra Logs MCP server (https://libra.exla.ai/logs/api/mcp)\n  description: A scoped read-only API key that you can revoke anytime from Settings; registered in the user-level MCP configuration, never in a repository file.\n  evidence: https://libra.exla.ai/mcp-server-for-logs\nnote: No OAuth is documented, so no scopes\
  \ artifact is written. InferX SDK docs do not describe API-key authentication.\n"
source_yaml_url: https://artifacts.apis.io/exla/authentication/exla-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Logging
- Observability
- Monitoring
- AI Agents
- Edge AI
- MCP
---
