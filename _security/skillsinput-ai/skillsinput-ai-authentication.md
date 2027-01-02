---
anonymous_access: true
api_key_in: []
auth_types:
- none
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: SKILLSINPUT.AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: SKILLSINPUT.AI secures its APIs with none across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SKILLSINPUT.AI
provider_slug: skillsinput-ai
scheme_count: 1
schemes:
- applies_to: https://mcp.skillsinput.ai/mcp
  description: No authentication. Connector is added by URL as a custom connector in the AI assistant.
  evidence: Connector address https://mcp.skillsinput.ai/mcp ... Free to use. No login required.
  name: none
  type: none
slug: skillsinput-ai-authentication
source_filename: skillsinput-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource:\n- https://skillsinput.ai/mcp.html\n- https://skillsinput.ai/llms.txt\ndocs: https://skillsinput.ai/mcp.html\nsummary:\n  types:\n  - none\n  note: The only programmatic surface is the remote MCP connector. The provider documents it as requiring no login or account; no API key, OAuth or token scheme is published. No OpenAPI contract exists to derive schemes from.\nschemes:\n- name: none\n  type: none\n  applies_to: https://mcp.skillsinput.ai/mcp\n  description: No authentication. Connector is added by URL as a custom connector in the AI assistant.\n  evidence: 'Connector address https://mcp.skillsinput.ai/mcp ... Free to use. No login required.'\n"
source_yaml_url: https://artifacts.apis.io/skillsinput-ai/authentication/skillsinput-ai-authentication.yml
summary_line: none · 1 scheme
tags:
- Company
- Careers
- Job Search
- Skills
- Artificial Intelligence
- MCP
- Resume
- Salary Data
---
