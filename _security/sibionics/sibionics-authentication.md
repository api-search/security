---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: SIBIONICS Authentication
name_suffix: Authentication
oauth_flows: []
overview: SIBIONICS declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: SIBIONICS
provider_slug: sibionics
scheme_count: 4
schemes:
- applies_to: https://www.sibionicscgm.com/api/ucp/mcp (tools/list, catalog discovery)
  evidence: A live anonymous tools/list returned 14 tools (examples/sibionics-ucp-mcp-tools-list.json); no securitySchemes are advertised in https://www.sibionicscgm.com/.well-known/ucp.
  id: anonymous
  type: none
- applies_to: agent-initiated server-to-server and hosted/remote browser traffic
  docs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth
  evidence: Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service's authentication requirements.
  id: web-bot-auth
  type: http-message-signatures
- applies_to: UCP MCP tool calls
  evidence: Tool input schemas require meta.ucp-agent.profile ("Agent profile URI for UCP discovery.") per examples/sibionics-ucp-mcp-tools-list.json.
  id: ucp-agent-profile
  type: agent-profile
- applies_to: complete_checkout
  evidence: Place orders and submit payment only with the buyer's authorization. Follow required review and approval steps.
  id: buyer-authorization
  note: Accelerated checkout through a connected Shop account (Shop skill) is described in llms.txt; it is Shopify's account, not a SIBIONICS credential.
  type: human-in-the-loop
slug: sibionics-authentication
source_filename: sibionics-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: SIBIONICS authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://www.sibionicscgm.com/llms.txt\ndocs: https://www.sibionicscgm.com/llms.txt\nscope: SIBIONICS Store UCP MCP (Shopify-hosted storefront commerce surface). SIBIONICS publishes no CGM device or glucose-data API, so nothing here covers glucose data.\nschemes:\n- id: anonymous\n  type: none\n  applies_to: https://www.sibionicscgm.com/api/ucp/mcp (tools/list, catalog discovery)\n  evidence: A live anonymous tools/list returned 14 tools (examples/sibionics-ucp-mcp-tools-list.json); no securitySchemes are advertised in https://www.sibionicscgm.com/.well-known/ucp.\n- id: web-bot-auth\n  type: http-message-signatures\n  applies_to: agent-initiated server-to-server and hosted/remote browser traffic\n  evidence: \"Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service's authentication\
  \ requirements.\"\n  docs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth\n- id: ucp-agent-profile\n  type: agent-profile\n  applies_to: UCP MCP tool calls\n  evidence: Tool input schemas require meta.ucp-agent.profile (\"Agent profile URI for UCP discovery.\") per examples/sibionics-ucp-mcp-tools-list.json.\n- id: buyer-authorization\n  type: human-in-the-loop\n  applies_to: complete_checkout\n  evidence: \"Place orders and submit payment only with the buyer's authorization. Follow required review and approval steps.\"\n  note: Accelerated checkout through a connected Shop account (Shop skill) is described in llms.txt; it is Shopify's account, not a SIBIONICS credential.\n"
source_yaml_url: https://artifacts.apis.io/sibionics/authentication/sibionics-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Medical Devices
- Continuous Glucose Monitoring
- Diabetes
- Healthcare
- Wearables
- Digital Health
---
