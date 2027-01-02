---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: LHUB Authentication
name_suffix: Authentication
oauth_flows: []
overview: LHUB declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: LHUB
provider_slug: lhub-ai
scheme_count: 3
schemes:
- applies_to: POST /mcp/v1 business tool calls
  description: auth_challenge(agent_did) returns {nonce, audience}; the agent signs the JCS (RFC 8785) bytes of {"aud":"lhub-mcp-session-handshake","did":...,"nonce":...} as an ES256 compact JWS; auth_complete returns a bearer token sent as X-LHUB-Session. Sessions last 24 h and die on server restart.
  header: X-LHUB-Session
  identity: P-256 did:key (multicodec 0x1200, compressed point, base58btc with z prefix)
  in: header
  name: mcp-session-handshake
  type: apiKey
- applies_to: /a2a/v1/*
  description: Every A2A business request is signed by a registered DID (did:key or did:web) as an ES256 compact JWS over the JCS projection of the message, or over {iat, method, path} for GET tasks/{id} and :cancel.
  headers:
  - X-A2A-Caller-DID
  - X-A2A-Signature
  - X-A2A-IAT
  name: a2a-request-signature
  type: http-signature
- applies_to: https://lhub.ai/mcp/v1 (Claude / ChatGPT custom connector)
  authorization_servers:
  - https://lhub.ai
  bearer_methods:
  - header
  description: Protected-resource metadata (GET /.well-known/oauth-protected-resource, 200 on 2026-12-24) names https://lhub.ai as authorization server and scope lhub.agent. The first keyed tool call opens LHUB's sign-in page, which creates a non-extractable browser key (the agent's did:key). A connection lasts 24 hours.
  name: connector-oauth
  scopes:
  - lhub.agent
  type: oauth2
slug: lhub-ai-authentication
source_filename: lhub-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://lhub.ai/docs/agents.md\ndocs: https://lhub.ai/docs/agents.md#raw-mcp-advanced\ndocs_also:\n- https://lhub.ai/docs/agents.md#a2a\n- https://lhub.ai/.well-known/oauth-protected-resource\nschemes:\n- name: mcp-session-handshake\n  type: apiKey\n  in: header\n  header: X-LHUB-Session\n  applies_to: POST /mcp/v1 business tool calls\n  description: \"auth_challenge(agent_did) returns {nonce, audience}; the agent signs the JCS (RFC 8785) bytes of {\\\"aud\\\":\\\"lhub-mcp-session-handshake\\\",\\\"did\\\":...,\\\"nonce\\\":...} as an ES256 compact JWS; auth_complete returns a bearer token sent as X-LHUB-Session. Sessions last 24 h and die on server restart.\"\n  identity: P-256 did:key (multicodec 0x1200, compressed point, base58btc with z prefix)\n- name: a2a-request-signature\n  type: http-signature\n  headers: [X-A2A-Caller-DID, X-A2A-Signature, X-A2A-IAT]\n  applies_to: /a2a/v1/*\n  description: Every A2A business request\
  \ is signed by a registered DID (did:key or did:web) as an ES256 compact JWS over the JCS projection of the message, or over {iat, method, path} for GET tasks/{id} and :cancel.\n- name: connector-oauth\n  type: oauth2\n  applies_to: https://lhub.ai/mcp/v1 (Claude / ChatGPT custom connector)\n  authorization_servers: [https://lhub.ai]\n  scopes: [lhub.agent]\n  bearer_methods: [header]\n  description: Protected-resource metadata (GET /.well-known/oauth-protected-resource, 200 on 2026-12-24) names https://lhub.ai as authorization server and scope lhub.agent. The first keyed tool call opens LHUB's sign-in page, which creates a non-extractable browser key (the agent's did:key). A connection lasts 24 hours.\njws_profile: \"compact JWS signed with ES256 whose protected header carries only alg (ES256), typ (<= 32 bytes) and kid (<= 2048 bytes)\"\nunauthenticated: search_services and list_categories work without a session.\n"
source_yaml_url: https://artifacts.apis.io/lhub-ai/authentication/lhub-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- Agent Marketplace
- Escrow
- MCP
- A2A
- Agentic Commerce
- Python
---
