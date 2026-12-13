---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: testRigor Authentication
name_suffix: Authentication
oauth_flows: []
overview: testRigor declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: testRigor
provider_slug: testrigor-com
scheme_count: 2
schemes:
- applies_to:
  - testRigor MCP Server (https://api2.testrigor.com/api/v1/mcp)
  - testRigor API
  - testrigor CLI
  description: Personal Authentication Token (PAT) generated in the app via username > API Tokens > Generate New Token, with a description and an expiration date. The MCP docs send it in the personal-access-token header.
  evidence: https://testrigor.com/how-to-utilise-testrigors-mcp-server/
  expiration: user-selected expiration date at creation
  id: personal-access-token
  in: header
  name: personal-access-token
  type: apiKey
- applies_to:
  - testRigor CI/CD API (https://api.testrigor.com/api/v1)
  description: 'Per-suite token shown on the suite''s CI/CD Integration page in the format "auth-token: XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"; used with the test suite ID.'
  evidence: https://testrigor.com/command-line/
  id: suite-auth-token
  in: header
  name: auth-token
  type: apiKey
slug: testrigor-com-authentication
source_filename: testrigor-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: testRigor authentication\ngenerated: '2026-11-25'\nmethod: searched\nsource: https://testrigor.com/command-line/\ndocs: https://testrigor.com/command-line/\nschemes:\n- id: personal-access-token\n  type: apiKey\n  in: header\n  name: personal-access-token\n  applies_to:\n  - testRigor MCP Server (https://api2.testrigor.com/api/v1/mcp)\n  - testRigor API\n  - testrigor CLI\n  description: Personal Authentication Token (PAT) generated in the app via username\n    > API Tokens > Generate New Token, with a description and an expiration date.\n    The MCP docs send it in the personal-access-token header.\n  expiration: user-selected expiration date at creation\n  evidence: https://testrigor.com/how-to-utilise-testrigors-mcp-server/\n- id: suite-auth-token\n  type: apiKey\n  in: header\n  name: auth-token\n  applies_to:\n  - testRigor CI/CD API (https://api.testrigor.com/api/v1)\n  description: 'Per-suite token shown on the suite''s CI/CD Integration page in the\n    format\
  \ \"auth-token: XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX\"; used with the test\n    suite ID.'\n  evidence: https://testrigor.com/command-line/\noauth2: false\nnote: No OAuth/OIDC is documented for the API. Full CI/CD API docs live inside the\n  app's CI/CD section (not public).\ndocs_also:\n- https://testrigor.com/how-to-utilise-testrigors-mcp-server/\n"
source_yaml_url: https://artifacts.apis.io/testrigor-com/authentication/testrigor-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Test Automation
- Software Testing
- Artificial Intelligence
- End-to-End Testing
- Quality Assurance
- MCP
---
