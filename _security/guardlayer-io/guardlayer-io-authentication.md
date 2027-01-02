---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: probed
name: GuardLayer Authentication
name_suffix: Authentication
oauth_flows: []
overview: GuardLayer declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: GuardLayer
provider_slug: guardlayer-io
scheme_count: 1
schemes:
- name: anonymous
  note: initialize and tools/list returned 200 with no credential on 2026-12-25; the MCP page states it is free with a per-IP rate limit.
  surface: MCP server https://www.guardlayer.io/api/mcp
  type: none
slug: guardlayer-io-authentication
source_filename: guardlayer-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://www.guardlayer.io/api/mcp\n- https://www.guardlayer.io/mcp\n- https://www.guardlayer.io/privacy\nschemes:\n- name: anonymous\n  type: none\n  surface: MCP server https://www.guardlayer.io/api/mcp\n  note: initialize and tools/list returned 200 with no credential on 2026-12-25; the MCP page states it is free with a per-IP rate limit.\nsummary:\n  mcp: no authentication; per-IP rate limiting\n  dashboard: Sign-in via GitHub or Google (privacy policy lists GitHub and Google for sign-in; Amazon SES delivers sign-in links). Not an API surface.\ndocs: https://www.guardlayer.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/guardlayer-io/authentication/guardlayer-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Security
- Static Analysis
- Supabase
- Next.js
- MCP
- Developer Tools
- Vulnerability Scanning
---
