---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Oaki AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Oaki AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Oaki AI
provider_slug: oaki-io
scheme_count: 1
schemes:
- applies_to: https://www.oaki.io/mcp
  evidence: Under Authentication, choose No sign in, then select Add.
  name: none
  type: none
slug: oaki-io-authentication
source_filename: oaki-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.oaki.io/assistants\ndocs: https://www.oaki.io/assistants\nsummary: The remote MCP connector at https://www.oaki.io/mcp is unauthenticated. The docs say \"There is no account and no sign-in\" and instruct Claude users to choose \"No sign in\" and ChatGPT users to \"choose no authentication\". No OpenAPI is published and no API keys or OAuth are documented.\nschemes:\n- name: none\n  type: none\n  applies_to: https://www.oaki.io/mcp\n  evidence: Under Authentication, choose No sign in, then select Add.\n"
source_yaml_url: https://artifacts.apis.io/oaki-io/authentication/oaki-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Job Search
- Recruiting
- Resumes
- Careers
- MCP
---
