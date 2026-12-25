---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Taiwan Garbage Truck Map Authentication
name_suffix: Authentication
oauth_flows: []
overview: Taiwan Garbage Truck Map declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Taiwan Garbage Truck Map
provider_slug: yukai-dev
scheme_count: 1
schemes:
- applies_to:
  - https://mcp.garbage.yukai.dev/mcp
  - https://mcp.garbage.yukai.dev/live
  - https://api.garbage.yukai.dev/v1
  - https://garbage.yukai.dev
  description: No authentication. llms.txt states the MCP endpoint is "Streamable HTTP, read-only, no authentication required"; the MCP README states "No authentication - all underlying data is public government open data and every tool is strictly read-only." The /live/<city>, /v1/community/<city> and open-data JSON files are plain unauthenticated GETs with CORS open.
  name: none
  type: none
slug: yukai-dev-authentication
source_filename: yukai-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://garbage.yukai.dev/llms.txt\ndocs: https://github.com/Yukaii/taiwan-garbage-truck-map/blob/main/mcp/README.md\nschemes:\n- type: none\n  name: none\n  description: No authentication. llms.txt states the MCP endpoint is \"Streamable HTTP, read-only, no authentication required\"; the MCP README states \"No authentication - all underlying data is public government open data and every tool is strictly read-only.\" The /live/<city>, /v1/community/<city> and open-data JSON files are plain unauthenticated GETs with CORS open.\n  applies_to:\n  - https://mcp.garbage.yukai.dev/mcp\n  - https://mcp.garbage.yukai.dev/live\n  - https://api.garbage.yukai.dev/v1\n  - https://garbage.yukai.dev\nnote: Optional server-side MCP_ALLOWED_ORIGINS (comma-separated allowlist for browser clients) is a deployment setting, not a caller credential.\n"
source_yaml_url: https://artifacts.apis.io/yukai-dev/authentication/yukai-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Taiwan
- Garbage Collection
- Recycling
- Open Data
- Maps
- MCP
- Municipal Services
- Open Source
---
