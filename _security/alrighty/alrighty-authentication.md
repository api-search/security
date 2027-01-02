---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Alrighty Authentication
name_suffix: Authentication
oauth_flows: []
overview: Alrighty declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Alrighty
provider_slug: alrighty
scheme_count: 1
schemes:
- description: The MCP server runs on the user's computer. Assistants launch `alrighty mcp` (~/.alrighty/bin/alrighty), which reads a token from Alrighty's settings, so no assistant config holds it. Alrighty makes a new token each time it starts.
  name: local-app-token
  quote: Assistants run `alrighty mcp`, which reads your token from Alrighty's settings, so no assistant's config holds it. Alrighty makes a new token each time it starts, and nothing needs setting up again.
  restrictions: Only programs on this computer can connect, and only with your token, which `alrighty mcp` reads from Alrighty's settings. Web pages are refused, even ones open in your browser.
  type: local-token
slug: alrighty-authentication
source_filename: alrighty-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Alrighty authentication\ngenerated: '2026-12-09'\nmethod: searched\nsource: https://alrighty.me/docs/mcp\ndocs: https://alrighty.me/docs/mcp\nschemes:\n- name: local-app-token\n  type: local-token\n  description: The MCP server runs on the user's computer. Assistants launch `alrighty mcp`\n    (~/.alrighty/bin/alrighty), which reads a token from Alrighty's settings, so no assistant config\n    holds it. Alrighty makes a new token each time it starts.\n  quote: Assistants run `alrighty mcp`, which reads your token from Alrighty's settings, so no assistant's\n    config holds it. Alrighty makes a new token each time it starts, and nothing needs setting up again.\n  restrictions: Only programs on this computer can connect, and only with your token, which `alrighty\n    mcp` reads from Alrighty's settings. Web pages are refused, even ones open in your browser.\nnote: No public remote API, OAuth scopes or API keys are documented. Mailbox access to Gmail, Outlook\n  and iCloud\
  \ is the user's own account sign-in inside the app (https://alrighty.me/docs/add-an-account),\n  not an API credential issued to developers.\n"
source_yaml_url: https://artifacts.apis.io/alrighty/authentication/alrighty-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Email
- Email Client
- Productivity
- Artificial Intelligence
- MCP
- Y Combinator
---
