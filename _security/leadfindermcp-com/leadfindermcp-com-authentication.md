---
anonymous_access: false
api_key_in: []
api_specs:
- filename: leadfindermcp-com-feedback-api-openapi.yml
  format: yaml
  label: Lead Finder MCP Feedback API
  slug: leadfindermcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadfindermcp-com/openapi/leadfindermcp-com-feedback-api-openapi.yml
- filename: leadfindermcp-com-leads-api-openapi.yml
  format: yaml
  label: Lead Finder MCP Leads API
  slug: leadfindermcp-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadfindermcp-com/openapi/leadfindermcp-com-leads-api-openapi.yml
auth_types: []
description: Lead Finder MCP authenticates requests using a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Lead Finder MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lead Finder MCP declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Lead Finder MCP
provider_slug: leadfindermcp-com
scheme_count: 1
schemes:
- evidence: 'Any MCP client:

    ```

    npx add-mcp@2 https://leadfindermcp.com/mcp -g --name leadfindermcp --header "Authorization: Bearer YOUR_KEY"

    ```'
  header: Authorization
  how_to_obtain: Obtain an API key (keys start with `lead_`) via the device flow described on the agent‑setup page.
  location: header
  name: Bearer
  type: http-bearer
slug: leadfindermcp-com-authentication
source_filename: leadfindermcp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://leadfindermcp.com/connect.md
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://leadfindermcp.com/connect.md\nsources:\n- https://leadfindermcp.com/connect.md\n- https://leadfindermcp.com/agent-setup.md\ndescription: Lead Finder MCP authenticates requests using a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Any MCP client:\n\n    ```\n\n    npx add-mcp@2 https://leadfindermcp.com/mcp -g --name leadfindermcp --header \"Authorization: Bearer YOUR_KEY\"\n\n    ```'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain an API key (keys start with `lead_`) via the device flow described on the agent‑setup page.\nnote: No OAuth2 flows, apiKey, or other authentication schemes are documented.\ndocs: https://leadfindermcp.com/connect.md\n"
source_yaml_url: https://artifacts.apis.io/leadfindermcp-com/authentication/leadfindermcp-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Lead Generation
- MCP
- Local Business
---
