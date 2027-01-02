---
anonymous_access: false
api_key_in: []
api_specs:
- filename: oroboros-design-com-agenten-api-openapi.yml
  format: yaml
  label: Oroboros Design Agenten API
  slug: oroboros-design-com-agenten-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oroboros-design-com/openapi/oroboros-design-com-agenten-api-openapi.yml
- filename: oroboros-design-com-trading-api-openapi.yml
  format: yaml
  label: Oroboros Design Trading API
  slug: oroboros-design-com-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oroboros-design-com/openapi/oroboros-design-com-trading-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: Oroboros Design Authentication
name_suffix: Authentication
oauth_flows: []
overview: Oroboros Design declares 6 security scheme(s) across its OpenAPI definitions.
provider_name: Oroboros Design
provider_slug: oroboros-design-com
scheme_count: 6
schemes:
- description: 'x402 v2, scheme exact, network eip155:8453, asset USDC: call a paid endpoint, receive 402 with PAYMENT-REQUIRED, retry with PAYMENT-SIGNATURE (EIP-3009); settled by the provider''s own server (facilitator Circle per the registry).'
  evidence: https://angel.oroboros-design.com/agenten/kasse
  name: x402
  type: payment
- description: Hash of a USDC transfer on Base to the payTo address, no more than 72 h old, one use.
  evidence: https://angel.oroboros-design.com/agenten/kasse
  header: X-PAYMENT-TX
  in: header
  name: payment_tx
  type: apiKey
- description: 'Prepaid key: a free key (500 calls, 30 days, from POST /key) or a card or x402 pack; over A2A it goes in metadata bundle_token.'
  evidence: https://angel.oroboros-design.com/openapi.json
  header: X-Bundle-Token
  in: header
  name: bundle_token
  type: apiKey
- description: Token returned by POST /agenten/signal/subscription, used on GET /agenten/signal/watch.
  evidence: https://angel.oroboros-design.com/openapi.json
  header: X-Subscription-Token
  in: header
  name: subscription_token
  type: apiKey
- description: 'Optional: identifies your agent. Not needed to call or to pay.'
  evidence: https://angel.oroboros-design.com/.well-known/agent-card.json
  header: X-API-Key
  in: header
  name: api_key
  type: apiKey
- authorization_url: https://angel.oroboros-design.com/oauth/authorize
  description: Only for the private conversation skill (gespraech).
  evidence: https://angel.oroboros-design.com/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  - refresh_token
  name: oauth
  pkce: S256
  registration_endpoint: https://angel.oroboros-design.com/oauth/register
  token_url: https://angel.oroboros-design.com/oauth/token
  type: oauth2
slug: oroboros-design-com-authentication
source_filename: oroboros-design-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://angel.oroboros-design.com/.well-known/agent-card.json\n- https://angel.oroboros-design.com/.well-known/oauth-authorization-server\n- https://angel.oroboros-design.com/agenten/kasse\n- https://angel.oroboros-design.com/openapi.json\n- https://angel.oroboros-design.com/key\ndocs: https://angel.oroboros-design.com/pricing\nsummary: 'No sign-up is required. Calls are authorised by payment rather than identity: x402 v2 (PAYMENT-REQUIRED on a 402, retried with PAYMENT-SIGNATURE, EIP-3009, USDC on Base), or a USDC transfer referenced\n  with X-PAYMENT-TX, or a prepaid key sent as X-Bundle-Token (free key from POST /key, or bought by card). Subscribers poll /watch with X-Subscription-Token. The A2A card also declares an optional X-API-Key\n  header and an OAuth 2.0 authorization-code flow used only for the private conversation skill (gespraech). The OpenAPI declares no securitySchemes.'\nschemes:\n- name: x402\n  type: payment\n\
  \  description: 'x402 v2, scheme exact, network eip155:8453, asset USDC: call a paid endpoint, receive 402 with PAYMENT-REQUIRED, retry with PAYMENT-SIGNATURE (EIP-3009); settled by the provider''s own server\n    (facilitator Circle per the registry).'\n  evidence: https://angel.oroboros-design.com/agenten/kasse\n- name: payment_tx\n  type: apiKey\n  in: header\n  header: X-PAYMENT-TX\n  description: Hash of a USDC transfer on Base to the payTo address, no more than 72 h old, one use.\n  evidence: https://angel.oroboros-design.com/agenten/kasse\n- name: bundle_token\n  type: apiKey\n  in: header\n  header: X-Bundle-Token\n  description: 'Prepaid key: a free key (500 calls, 30 days, from POST /key) or a card or x402 pack; over A2A it goes in metadata bundle_token.'\n  evidence: https://angel.oroboros-design.com/openapi.json\n- name: subscription_token\n  type: apiKey\n  in: header\n  header: X-Subscription-Token\n  description: Token returned by POST /agenten/signal/subscription, used\
  \ on GET /agenten/signal/watch.\n  evidence: https://angel.oroboros-design.com/openapi.json\n- name: api_key\n  type: apiKey\n  in: header\n  header: X-API-Key\n  description: 'Optional: identifies your agent. Not needed to call or to pay.'\n  evidence: https://angel.oroboros-design.com/.well-known/agent-card.json\n- name: oauth\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_url: https://angel.oroboros-design.com/oauth/authorize\n  token_url: https://angel.oroboros-design.com/oauth/token\n  registration_endpoint: https://angel.oroboros-design.com/oauth/register\n  description: Only for the private conversation skill (gespraech).\n  evidence: https://angel.oroboros-design.com/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/oroboros-design-com/authentication/oroboros-design-com-authentication.yml
summary_line: 6 schemes
tags:
- AI Agents
- A2A
- MCP
- x402
- Agentic Payments
- Cryptocurrency
- Trading Signals
- Prompt Injection
- Web Scraping
- Security
---
