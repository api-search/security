---
anonymous_access: false
api_key_in: []
api_specs:
- filename: macromcp-com-api-openapi.json
  format: json
  label: Macro MCP Api API
  slug: macro-mcp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macromcp-com/openapi/_original/macromcp-com-api-openapi.json
auth_types: []
description: Macro MCP authenticates requests using an HTTP Bearer token passed in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Macro MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Macro MCP declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Macro MCP
provider_slug: macromcp-com
scheme_count: 1
schemes:
- evidence: 'Any MCP client:

    ```

    npx add-mcp@2 https://macromcp.com/mcp -g --name macromcp --header "Authorization: Bearer YOUR_KEY"

    ```'
  header: Authorization
  how_to_obtain: 'Obtain an API key (starting with `mac_`) via the device flow: POST to https://macromcp.com/agent/start to receive a `verify_url` and `user_code`, approve the request, then poll https://macromcp.com/agent/token until a `key` is returned.'
  location: header
  name: Bearer
  type: http-bearer
slug: macromcp-com-authentication
source_filename: macromcp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://macromcp.com/connect.md
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://macromcp.com/connect.md\nsources:\n- https://macromcp.com/connect.md\n- https://macromcp.com/agent-setup.md\ndescription: Macro MCP authenticates requests using an HTTP Bearer token passed in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Any MCP client:\n\n    ```\n\n    npx add-mcp@2 https://macromcp.com/mcp -g --name macromcp --header \"Authorization: Bearer YOUR_KEY\"\n\n    ```'\n  location: header\n  header: Authorization\n  how_to_obtain: 'Obtain an API key (starting with `mac_`) via the device flow: POST to https://macromcp.com/agent/start to receive a `verify_url`\n    and `user_code`, approve the request, then poll https://macromcp.com/agent/token until a `key` is returned.'\ndocs: https://macromcp.com/connect.md\n"
source_yaml_url: https://artifacts.apis.io/macromcp-com/authentication/macromcp-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Economic Data
- AI Tools
- MCP Server
- REST API
---
