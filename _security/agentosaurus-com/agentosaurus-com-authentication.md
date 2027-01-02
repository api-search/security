---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Agentosaurus Authentication
name_suffix: Authentication
oauth_flows: []
overview: Agentosaurus declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Agentosaurus
provider_slug: agentosaurus-com
scheme_count: 3
schemes:
- applies_to: MCP server, A2A free-text questions, /agents/*.txt and .json reads, order registration
  description: 'Agent card authentication.read: "none"; write: "none (rate limited, 20 requests/hour per address)".'
  name: none
  type: none
- applies_to: order-status endpoints (A2A skill check_order_status)
  description: 'The DRF token issued with an account. Send it as `Authorization: Token <key>`. Only the order-status endpoints read it.'
  format: Token <key>
  header: Authorization
  in: header
  name: drfToken
  type: apiKey
- applies_to: https://agentosaurus.com/a2a
  description: Optional Bearer key issued by Agentosaurus for /a2a; free-text questions are answered with no key.
  name: a2aKey
  optional: true
  scheme: bearer
  type: http
slug: agentosaurus-com-authentication
source_filename: agentosaurus-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://agentosaurus.com/.well-known/agent-card.json\ndocs: https://agentosaurus.com/agents/order.txt\nsummary: 'Reading prices, quotes, the catalog and the MCP/A2A surfaces needs no credential. Order status read-back uses a Django REST Framework token sent as \"Authorization: Token <key>\"; an optional Bearer key issued by Agentosaurus can be sent to /a2a.'\nschemes:\n- name: none\n  type: none\n  applies_to: MCP server, A2A free-text questions, /agents/*.txt and .json reads, order registration\n  description: 'Agent card authentication.read: \"none\"; write: \"none (rate limited, 20 requests/hour per address)\".'\n- name: drfToken\n  type: apiKey\n  in: header\n  header: Authorization\n  format: Token <key>\n  applies_to: order-status endpoints (A2A skill check_order_status)\n  description: 'The DRF token issued with an account. Send it as `Authorization: Token <key>`. Only the order-status endpoints read it.'\n- name: a2aKey\n\
  \  type: http\n  scheme: bearer\n  applies_to: https://agentosaurus.com/a2a\n  optional: true\n  description: Optional Bearer key issued by Agentosaurus for /a2a; free-text questions are answered with no key.\n"
source_yaml_url: https://artifacts.apis.io/agentosaurus-com/authentication/agentosaurus-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- AI Safety
- MCP
- A2A
- AI Governance
- Model Training
- Sustainability
---
