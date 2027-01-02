---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Skipshit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Skipshit declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Skipshit
provider_slug: skipshit-com
scheme_count: 2
schemes:
- description: 'Terms section 3: "You are responsible for maintaining the confidentiality of your account credentials and API keys"; "We may revoke any credential at any time". apis.yml records the MCP endpoint as authorized with a Bearer API key; tools/list is readable anonymously.'
  name: Skipshit account API key
  type: apiKey
- description: 'Homepage FAQ: "add Skipshit as a custom connector in Claude or ChatGPT, authorize once, and you''re live." The authorization flow itself is not documented publicly.'
  type: connector-authorization
slug: skipshit-com-authentication
source_filename: skipshit-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://skipshit.com/legal/terms\ndocs: https://skipshit.com/\nschemes:\n- type: apiKey\n  name: Skipshit account API key\n  description: 'Terms section 3: \"You are responsible for maintaining the confidentiality of your account credentials and API keys\"; \"We may revoke any credential at any time\". apis.yml records the MCP endpoint as authorized with a Bearer API key; tools/list is readable anonymously.'\n- type: connector-authorization\n  description: 'Homepage FAQ: \"add Skipshit as a custom connector in Claude or ChatGPT, authorize once, and you''re live.\" The authorization flow itself is not documented publicly.'\nnote: No public authentication reference page; no OAuth scopes are documented.\n"
source_yaml_url: https://artifacts.apis.io/skipshit-com/authentication/skipshit-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Skip Tracing
- People Search
- Property Records
- MCP
- AI Assistant
- Data Enrichment
---
