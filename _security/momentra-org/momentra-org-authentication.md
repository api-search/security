---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: momentra-org-openapi.yml
  format: yaml
  label: Momentra Events API
  slug: momentra-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/momentra-org/openapi/momentra-org-openapi.yml
- filename: momentra-org-zeroclick-agent-openapi.yml
  format: yaml
  label: Momentra ZeroClick Agent API
  slug: momentra-zeroclick-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/momentra-org/openapi/momentra-org-zeroclick-agent-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: derived
name: Momentra Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Momentra secures its APIs with apiKey, http, and oauth2 across 6 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Momentra
provider_slug: momentra-org
scheme_count: 6
schemes:
- description: ZeroClick-signed request. ZeroClick verifies payment, HMAC-signs the request (zc-signature plus zc-request-id and zc-agent-id), and forwards it. The backend verifies the signature before anything else.
  in: header
  name: zeroClick
  parameter: zc-signature
  sources:
  - openapi/momentra-org-openapi.yml
  type: apiKey
- bearerFormat: mck_
  description: 'Plain bearer token: Authorization: Bearer mck_… . An account-bound connect token (WordPress, Apify) or OAuth2 access token (Zapier, Make). Resolves to your Momentra account, credit balance and event ownership. Billing is prepaid credits: 1 credit = 1 event = $0.01; indexing is free.'
  name: mckBearer
  scheme: bearer
  sources:
  - openapi/momentra-org-openapi.yml
  - openapi/momentra-org-zeroclick-agent-openapi.yml
  type: http
- description: 'MCP auth: OAuth 2.1 + PKCE with Client ID Metadata Documents (CIMD). Authorization-server metadata (RFC 8414) and protected-resource metadata (RFC 9728) are served from the MCP endpoint origin (mcp.momentra.org).'
  flows:
  - authorizationUrl: https://mcp.momentra.org/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://mcp.momentra.org/token
  name: oauth2
  sources:
  - openapi/momentra-org-openapi.yml
  type: oauth2
- description: 'Pay-per-use access. An unpaid call returns 402 Payment Required with a signed challenge; settle it with a supported payment method (x402 or MPP today) and retry with the proof in this header (x402) or as Authorization: Payment (MPP; use ZC-Agent-Authorization for a separate buyer bearer). No upstream API key is needed, and an agent without a payment method can set one up instantly at no cost.'
  in: header
  name: payPerUse
  parameter: x-payment
  sources:
  - openapi/momentra-org-zeroclick-agent-openapi.yml
  type: apiKey
- description: Signed $0 x402 proof from the 402 challenge
  in: header
  name: sellerAgentX402
  parameter: Payment-Signature
  sources:
  - openapi/momentra-org-zeroclick-agent-openapi.yml
  type: apiKey
- description: Signed $0 MPP proof from the 402 challenge
  name: sellerAgentMpp
  scheme: Payment
  sources:
  - openapi/momentra-org-zeroclick-agent-openapi.yml
  type: http
slug: momentra-org-authentication
source_filename: momentra-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/momentra-org-openapi.yml, openapi/momentra-org-zeroclick-agent-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: zeroClick\n  type: apiKey\n  in: header\n  parameter: zc-signature\n  description: ZeroClick-signed request. ZeroClick verifies payment, HMAC-signs the request\n    (zc-signature plus zc-request-id and zc-agent-id), and forwards it. The backend verifies\n    the signature before anything else.\n  sources:\n  - openapi/momentra-org-openapi.yml\n- name: mckBearer\n  type: http\n  scheme: bearer\n  bearerFormat: mck_\n  description: 'Plain bearer token: Authorization: Bearer mck_… . An account-bound connect token\n    (WordPress, Apify) or OAuth2 access token (Zapier, Make). Resolves to your Momentra account,\n    credit balance and event ownership. Billing is prepaid credits: 1 credit = 1 event = $0.01;\n  \
  \  indexing is free.'\n  sources:\n  - openapi/momentra-org-openapi.yml\n  - openapi/momentra-org-zeroclick-agent-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.momentra.org/authorize\n    tokenUrl: https://mcp.momentra.org/token\n    scopes: 1\n  description: 'MCP auth: OAuth 2.1 + PKCE with Client ID Metadata Documents (CIMD). Authorization-server\n    metadata (RFC 8414) and protected-resource metadata (RFC 9728) are served from the MCP endpoint\n    origin (mcp.momentra.org).'\n  sources:\n  - openapi/momentra-org-openapi.yml\n- name: payPerUse\n  type: apiKey\n  in: header\n  parameter: x-payment\n  description: 'Pay-per-use access. An unpaid call returns 402 Payment Required with a signed\n    challenge; settle it with a supported payment method (x402 or MPP today) and retry with\n    the proof in this header (x402) or as Authorization: Payment (MPP; use ZC-Agent-Authorization\n    for a separate buyer bearer).\
  \ No upstream API key is needed, and an agent without a payment\n    method can set one up instantly at no cost.'\n  sources:\n  - openapi/momentra-org-zeroclick-agent-openapi.yml\n- name: sellerAgentX402\n  type: apiKey\n  in: header\n  parameter: Payment-Signature\n  description: Signed $0 x402 proof from the 402 challenge\n  sources:\n  - openapi/momentra-org-zeroclick-agent-openapi.yml\n- name: sellerAgentMpp\n  type: http\n  scheme: Payment\n  description: Signed $0 MPP proof from the 402 challenge\n  sources:\n  - openapi/momentra-org-zeroclick-agent-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/momentra-org/authentication/momentra-org-authentication.yml
summary_line: apiKey/http/oauth2 · 6 schemes
tags:
- Event
- Local Events
- Calendar
- Event Data
- MCP
- Agents
---
