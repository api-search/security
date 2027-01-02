---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SOCRadar Authentication
name_suffix: Authentication
oauth_flows: []
overview: SOCRadar declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SOCRadar
provider_slug: socradar
scheme_count: 2
schemes:
- applies_to:
  - SOCRadar Standard APIs
  - SOCRadar Advanced APIs
  - SOCRadar Multi-Tenant Management APIs
  evidence: Enable Standard APIs via a single API key, with access automatically configured based on the platform modules licensed by your organization.
  location: null
  name: SOCRadar API key
  note: SOCRadar's public pages do not say whether the key travels in a header or a query parameter; the API reference at platform.socradar.com/docs requires a platform login and was not read. Keys are managed in the API Management Dashboard ("Track usage, monitor every request, and enforce tighter access controls across your SOCRadar API keys from one place.").
  type: apiKey
- applies_to:
  - SOCRadar MCP Server
  evidence: See mcp/socradar-mcp.yml (https://mcp.socradar.com answered 401 "Missing Bearer token." and publishes oauth-protected-resource metadata).
  name: SOCRadar MCP Server OAuth
  type: oauth2
slug: socradar-authentication
source_filename: socradar-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://socradar.io/socradar-apis/\ndocs: https://platform.socradar.com/docs\nschemes:\n- name: SOCRadar API key\n  type: apiKey\n  applies_to: [SOCRadar Standard APIs, SOCRadar Advanced APIs, SOCRadar Multi-Tenant Management APIs]\n  evidence: \"Enable Standard APIs via a single API key, with access automatically configured based on the platform modules licensed by your organization.\"\n  location: null\n  note: >-\n    SOCRadar's public pages do not say whether the key travels in a header or a query\n    parameter; the API reference at platform.socradar.com/docs requires a platform login and\n    was not read. Keys are managed in the API Management Dashboard (\"Track usage, monitor\n    every request, and enforce tighter access controls across your SOCRadar API keys from one place.\").\n- name: SOCRadar MCP Server OAuth\n  type: oauth2\n  applies_to: [SOCRadar MCP Server]\n  evidence: See mcp/socradar-mcp.yml (https://mcp.socradar.com\
  \ answered 401 \"Missing Bearer token.\" and publishes oauth-protected-resource metadata).\n"
source_yaml_url: https://artifacts.apis.io/socradar/authentication/socradar-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cybersecurity
- Threat Intelligence
- Dark Web Monitoring
- Attack Surface Management
- Brand Protection
- Digital Risk Protection
---
