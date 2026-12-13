---
anonymous_access: false
api_key_in: []
auth_types: []
description: Connect an MCP client to your Squall Studio account with a bearer API key.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Squall Studio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Squall Studio declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Squall Studio
provider_slug: squallstudio-com
scheme_count: 1
schemes:
- evidence: 'Header Authorization: Bearer YOUR_SQUALL_API_KEY'
  header: Authorization
  how_to_obtain: Create an API key on the API keys page in Squall Studio and copy the token when it is shown.
  location: header
  name: Bearer
  type: http-bearer
slug: squallstudio-com-authentication
source_filename: squallstudio-com-authentication.yml
source_heading: Authentication Profile
source_url: https://squallstudio.com/docs/mcp/getting-started
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://squallstudio.com/docs/mcp/getting-started\nsources:\n- https://squallstudio.com/docs/mcp/getting-started\n- https://squallstudio.com/docs/mcp/codex\ndescription: Connect an MCP client to your Squall Studio account with a bearer API key.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Header Authorization: Bearer YOUR_SQUALL_API_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key on the API keys page in Squall Studio and copy the token when it is shown.\ndocs: https://squallstudio.com/docs/mcp/getting-started\n"
source_yaml_url: https://artifacts.apis.io/squallstudio-com/authentication/squallstudio-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Video
- Generation
- Film
- Storytelling
---
