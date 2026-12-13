---
anonymous_access: false
api_key_in: []
api_specs:
- filename: watchgoose-com-management-api-v3-api-openapi.yml
  format: yaml
  label: Watchgoose Management API v3 API
  slug: watchgoose-com-management-api-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watchgoose-com/openapi/watchgoose-com-management-api-v3-api-openapi.yml
- filename: watchgoose-com-pinging-api-api-openapi.yml
  format: yaml
  label: Watchgoose Pinging API
  slug: watchgoose-com-pinging-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watchgoose-com/openapi/watchgoose-com-pinging-api-api-openapi.yml
auth_types: []
description: Authentication schemes for Watchgoose MCP
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Watchgoose Authentication
name_suffix: Authentication
oauth_flows: []
overview: Watchgoose declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Watchgoose
provider_slug: watchgoose-com
scheme_count: 1
schemes:
- evidence: '"bearer_methods_supported":["header"]'
  header: Authorization
  location: header
  name: Bearer
  scopes:
  - mcp:read
  - mcp:write
  type: http-bearer
slug: watchgoose-com-authentication
source_filename: watchgoose-com-authentication.yml
source_heading: Authentication Profile
source_url: https://mcp.watchgoose.com/.well-known/oauth-protected-resource/mcp
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://mcp.watchgoose.com/.well-known/oauth-protected-resource/mcp\nsources:\n- https://mcp.watchgoose.com/.well-known/oauth-protected-resource/mcp\ndescription: Authentication schemes for Watchgoose MCP\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: '\"bearer_methods_supported\":[\"header\"]'\n  location: header\n  header: Authorization\n  scopes:\n  - mcp:read\n  - mcp:write\ndocs: https://mcp.watchgoose.com/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/watchgoose-com/authentication/watchgoose-com-authentication.yml
summary_line: 1 scheme
tags:
- Cron Monitoring
- Backup Monitoring
- Scheduled Tasks
---
