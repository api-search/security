---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Embedder Authentication
name_suffix: Authentication
oauth_flows: []
overview: Embedder declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Embedder
provider_slug: embedder
scheme_count: 2
schemes:
- description: 'The CLI and VS Code extension sign in through the browser: "The Sign In screen shows a one-time code, and your browser opens the Connect VS Code page ... Enter the code and select Authorize". No API keys are documented; Embedder publishes no REST API.'
  type: device-code
- description: Third-party Perforce Validate token read from the environment variable named in "Validate token variable" (default QAC_VALIDATE_TOKEN); sent only to the --server origin. Not an Embedder credential.
  docs: https://docs.embedder.com/headless/cli-reference.md
  in: env
  name: QAC_VALIDATE_TOKEN
  type: apiKey
slug: embedder-authentication
source_filename: embedder-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Embedder authentication\ngenerated: '2026-12-15'\nmethod: searched\nsource: https://docs.embedder.com/cli/overview.md\ndocs: https://docs.embedder.com/cli/overview.md\nschemes:\n- type: device-code\n  description: 'The CLI and VS Code extension sign in through the browser: \"The Sign In screen shows a one-time code, and your browser opens the Connect VS Code page ... Enter the code and select Authorize\". No API keys are documented; Embedder publishes no REST API.'\n- type: apiKey\n  in: env\n  name: QAC_VALIDATE_TOKEN\n  description: Third-party Perforce Validate token read from the environment variable named in \"Validate token variable\" (default QAC_VALIDATE_TOKEN); sent only to the --server origin. Not an Embedder credential.\n  docs: https://docs.embedder.com/headless/cli-reference.md\nnote: The documentation MCP server at https://docs.embedder.com/mcp is anonymous.\n"
source_yaml_url: https://artifacts.apis.io/embedder/authentication/embedder-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Embedded Systems
- Firmware
- Hardware
- Developer Tools
- Testing
---
