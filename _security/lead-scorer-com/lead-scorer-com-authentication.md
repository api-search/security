---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Lead Scorer by NYMPHAR.AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lead Scorer by NYMPHAR.AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Lead Scorer by NYMPHAR.AI
provider_slug: lead-scorer-com
scheme_count: 2
schemes:
- evidence: OAuth 2.1 is the recommended authentication method.
  name: OAuth 2.1
  type: oauth2
- evidence: 'For clients without OAuth support, an MCP API key in the Authorization: Bearer header serves as a manual fallback, as shown in the provided Cursor configuration.'
  header: Authorization
  location: header
  name: MCP API key
  type: apiKey
slug: lead-scorer-com-authentication
source_filename: lead-scorer-com-authentication.yml
source_heading: Authentication Profile
source_url: https://lead-scorer.com/docs/getting-started
source_yaml: "generated: '2026-12-12'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://lead-scorer.com/docs/getting-started\nsources:\n- https://lead-scorer.com/docs/getting-started\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: OAuth 2.1 is the recommended authentication method.\n- type: apiKey\n  name: MCP API key\n  evidence: 'For clients without OAuth support, an MCP API key in the Authorization: Bearer header serves as a manual fallback, as shown in the\n    provided Cursor configuration.'\n  location: header\n  header: Authorization\ndocs: https://lead-scorer.com/docs/getting-started\n"
source_yaml_url: https://artifacts.apis.io/lead-scorer-com/authentication/lead-scorer-com-authentication.yml
summary_line: 2 schemes
tags:
- AI SDR
- B2B Outreach
- CRM Integration
- Content Creation
---
