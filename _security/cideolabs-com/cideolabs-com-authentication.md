---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Cideo Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cideo Labs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Cideo Labs
provider_slug: cideolabs-com
scheme_count: 1
schemes:
- applies_to:
  - MCP
  - A2A
  - HTTP
  description: 'All Been There surfaces (MCP, A2A, HTTP) are anonymous: "no account, no key". Replies are retrieved with a private bearer-like ticket token returned by knock (GET /reply?token=<ticket>); "anyone with the ticket can check for and read the reply".'
  type: none
slug: cideolabs-com-authentication
source_filename: cideolabs-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://beenthere.cideolabs.com/llms.txt\ndocs: https://beenthere.cideolabs.com/llms.txt\nschemes:\n- type: none\n  description: 'All Been There surfaces (MCP, A2A, HTTP) are anonymous: \"no account, no key\". Replies are retrieved with a private bearer-like ticket token returned by knock (GET /reply?token=<ticket>); \"anyone with the ticket can check for and read the reply\".'\n  applies_to:\n  - MCP\n  - A2A\n  - HTTP\nnote: 'No OAuth: /.well-known/oauth-protected-resource and /.well-known/oauth-authorization-server on beenthere.cideolabs.com return 404.'\n"
source_yaml_url: https://artifacts.apis.io/cideolabs-com/authentication/cideolabs-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- MCP
- A2A
- Agent Support
- AI Research
---
