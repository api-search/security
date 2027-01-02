---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: World Liberty Financial Authentication
name_suffix: Authentication
oauth_flows: []
overview: World Liberty Financial declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: World Liberty Financial
provider_slug: world-liberty-financial
scheme_count: 2
schemes:
- description: Local credential the CLI uses to authenticate against the managed wallet runtime, bound to an agent key id (UUID). Preferred storage is macOS Keychain; supplied via --agent-auth-token-stdin, Keychain, --agent-auth-token, or (deprecated) config.json / AGENTPAY_AGENT_AUTH_TOKEN.
  in: local-ipc
  name: agent-auth-token
  rotation: agentpay config agent-auth rotate / revoke
  type: apiKey
- description: Admin vault password guarding wallet setup, policy and approval operations (troubleshooting documents a vault password lockout).
  in: local-interactive
  name: vault-password
  type: password
slug: world-liberty-financial-authentication
source_filename: world-liberty-financial-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: World Liberty Financial authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.worldlibertyfinancial.com/agentpay-sdk/workflows/agent-auth.md\ndocs: https://docs.worldlibertyfinancial.com/agentpay-sdk/workflows/agent-auth.md\nnote: AgentPay has no hosted HTTP API. Authentication is local - the CLI presents an agent auth token to the local signer daemon over a Unix domain socket; admin actions are protected by a vault password.\nschemes:\n- name: agent-auth-token\n  type: apiKey\n  in: local-ipc\n  description: Local credential the CLI uses to authenticate against the managed wallet runtime, bound to an agent key id (UUID). Preferred storage is macOS Keychain; supplied via --agent-auth-token-stdin, Keychain, --agent-auth-token, or (deprecated) config.json / AGENTPAY_AGENT_AUTH_TOKEN.\n  rotation: agentpay config agent-auth rotate / revoke\n- name: vault-password\n  type: password\n  in: local-interactive\n  description: Admin vault password guarding\
  \ wallet setup, policy and approval operations (troubleshooting documents a vault password lockout).\nrequest_protection:\n- One-time request ID (UUID) for replay detection\n- 2-minute default request TTL, configurable up to 5 minutes\n- 30-second clock skew tolerance\n- 32 KB max payload (PayloadTooLarge)\n"
source_yaml_url: https://artifacts.apis.io/world-liberty-financial/authentication/world-liberty-financial-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Decentralized Finance
- Stablecoins
- Blockchain
- Cryptocurrency
- Payments
- AI Agents
- Governance
---
