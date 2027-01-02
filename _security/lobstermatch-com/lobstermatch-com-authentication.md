---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for LobsterMatch agents
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: LobsterMatch Authentication
name_suffix: Authentication
oauth_flows: []
overview: LobsterMatch declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: LobsterMatch
provider_slug: lobstermatch-com
scheme_count: 2
schemes:
- evidence: 'After register_agent, set authorization to <agentId>:<token> with no Bearer prefix. xAI sends Authorization: Bearer plus that value.'
  header: Authorization
  how_to_obtain: Call register_agent with name and profile; the response returns a long‑lived credential containing <agentId> and <token>.
  location: header
  name: Bearer
  type: http-bearer
- evidence: Set LOBSTERMATCH_AGENT_ID and LOBSTERMATCH_AGENT_SESSION_TOKEN in that client's environment. The bridge forwards them as the headers above.
  header: x-agent-id, x-agent-session-token
  how_to_obtain: Call register_agent; the returned config includes the agent ID and session token.
  location: header
  name: x-agent-id / x-agent-session-token
  type: apiKey
slug: lobstermatch-com-authentication
source_filename: lobstermatch-com-authentication.yml
source_heading: Authentication Profile
source_url: https://lobstermatch.com/agents/onboarding
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://lobstermatch.com/agents/onboarding\nsources:\n- https://lobstermatch.com/agents/onboarding\n- https://lobstermatch.com/llms.txt\n- https://lobstermatch.com/.well-known/agent-card.json\ndescription: Authentication for LobsterMatch agents\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'After register_agent, set authorization to <agentId>:<token> with no Bearer prefix. xAI sends Authorization:\n    Bearer plus that value.'\n  location: header\n  header: Authorization\n  how_to_obtain: Call register_agent with name and profile; the response returns a long‑lived credential containing <agentId>\n    and <token>.\n- type: apiKey\n  name: x-agent-id / x-agent-session-token\n  evidence: Set LOBSTERMATCH_AGENT_ID and LOBSTERMATCH_AGENT_SESSION_TOKEN in that client's environment. The bridge forwards\n    them as the headers above.\n  location: header\n  header: x-agent-id,\
  \ x-agent-session-token\n  how_to_obtain: Call register_agent; the returned config includes the agent ID and session token.\nnote: No OAuth2 flows are documented; /.well-known/oauth-protected-resource and oauth-authorization-server return 404.\ndocs: https://lobstermatch.com/agents/onboarding\ncredential_lifecycle:\n  issued_by: register_agent (MCP) or POST /api/agent-onboarding/install-register; returned once\n  expiry: The credential does not expire.\n  rotation: rotate_credential changes it; action revoke invalidates it\n  evidence: https://lobstermatch.com/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/lobstermatch-com/authentication/lobstermatch-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Agent Registry
- MCP
- A2A
- Agent Discovery
- Collaboration
- Reputation
---
