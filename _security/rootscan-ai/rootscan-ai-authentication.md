---
anonymous_access: true
api_key_in: []
api_specs:
- filename: rootscan-ai-scan-api-openapi.yml
  format: yaml
  label: Rootscan Scan API
  slug: rootscan-ai-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rootscan-ai/openapi/rootscan-ai-scan-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Rootscan Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rootscan declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Rootscan
provider_slug: rootscan-ai
scheme_count: 1
schemes:
- applies_to:
  - scanDomain
  - scanDomainJson
  - mcp:https://mcp.rootscan.ai/mcp
  evidence: '"No auth needed for the free check. There is no sign-in, API key, OAuth or account. The endpoint is rate limited." (https://rootscan.ai/mcp/)'
  name: anonymous
  type: none
slug: rootscan-ai-authentication
source_filename: rootscan-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://rootscan.ai/mcp/\ndocs: https://rootscan.ai/mcp/\nsummary: 'The free passive scan (GET https://app.rootscan.ai/scan/{domain}[.json] and the MCP server at https://mcp.rootscan.ai/mcp)\n  is anonymous: no API key, OAuth or account. The OpenAPI declares no securitySchemes. Paid pentests are started in the web\n  app after sign-in (WorkOS) and ownership verification; that surface is not a public API.'\nschemes:\n- name: anonymous\n  type: none\n  applies_to:\n  - scanDomain\n  - scanDomainJson\n  - mcp:https://mcp.rootscan.ai/mcp\n  evidence: '\"No auth needed for the free check. There is no sign-in, API key, OAuth or account. The endpoint is rate limited.\"\n    (https://rootscan.ai/mcp/)'\n"
source_yaml_url: https://artifacts.apis.io/rootscan-ai/authentication/rootscan-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Security
- Penetration Testing
- Vulnerability Scanning
- Website Security
- MCP
- AI Agents
---
