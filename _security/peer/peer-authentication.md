---
anonymous_access: true
api_key_in: []
api_specs:
- filename: peer-openapi-generated.yml
  format: yaml
  label: Peer Freight Quote Request API
  slug: quote-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peer/openapi/_ae-authored/peer-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Peer Freight Authentication
name_suffix: Authentication
oauth_flows: []
overview: Peer Freight declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Peer Freight
provider_slug: peer
scheme_count: 2
schemes:
- applies_to:
  - Quote Request API
  - MCP server
  description: 'No API key required. Send JSON with Content-Type: application/json and supply a company email in contact.contactEmail.'
  type: none
- description: The private submission_reference returned on submit acts as a capability; the docs say to keep it private because it grants access to status and answers.
  type: bearer-reference
slug: peer-authentication
source_filename: peer-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Peer Freight authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://peerfreight.ai/mcp.md\ndocs: https://peerfreight.ai/mcp.md\nschemes:\n- type: none\n  description: 'No API key required. Send JSON with Content-Type: application/json and supply a company email in contact.contactEmail.'\n  applies_to: [Quote Request API, MCP server]\n- type: bearer-reference\n  description: The private submission_reference returned on submit acts as a capability; the docs say to keep it private because it grants access to status and answers.\nmcp:\n  endpoint: https://peerfreight.ai/api/mcp\n  auth: none\n  evidence: Connect to https://peerfreight.ai/api/mcp over Streamable HTTP. No authentication required.\n"
source_yaml_url: https://artifacts.apis.io/peer/authentication/peer-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Freight
- Logistics
- Trucking
- Freight Brokerage
- Shipping
- Quotes
- MCP
- Artificial Intelligence
- Transportation
---
