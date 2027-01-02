---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Tallyalong Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tallyalong declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tallyalong
provider_slug: stumason-dev
scheme_count: 1
schemes:
- applies_to: https://tallyalong.stumason.dev/mcp
  evidence: '"No sign-in and no API key." (assistants page); initialize and tools/list answered HTTP 200 anonymously on 2026-12-24, and no /.well-known/oauth-protected-resource is served (404).'
  name: none
  type: none
slug: stumason-dev-authentication
source_filename: stumason-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://tallyalong.stumason.dev/assistants\ndocs: https://tallyalong.stumason.dev/assistants\nsummary: The Tallyalong MCP server is open; it requires no sign-in and no API key.\nschemes:\n- name: none\n  type: none\n  applies_to: https://tallyalong.stumason.dev/mcp\n  evidence: '\"No sign-in and no API key.\" (assistants page); initialize and tools/list answered HTTP 200 anonymously\n    on 2026-12-24, and no /.well-known/oauth-protected-resource is served (404).'\n"
source_yaml_url: https://artifacts.apis.io/stumason-dev/authentication/stumason-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- Habit Tracking
- Fitness
- Challenges
- Personal Finance
- AI Assistant
---
