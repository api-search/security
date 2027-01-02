---
anonymous_access: false
api_key_in: []
api_specs:
- filename: boundra-io-evaluate-api-openapi.yml
  format: yaml
  label: Boundra Evaluate API
  slug: boundra-io-evaluate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boundra-io/openapi/boundra-io-evaluate-api-openapi.yml
- filename: boundra-io-evaluations-api-openapi.yml
  format: yaml
  label: Boundra Evaluations API
  slug: boundra-io-evaluations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boundra-io/openapi/boundra-io-evaluations-api-openapi.yml
- filename: boundra-io-revenue-api-openapi.yml
  format: yaml
  label: Boundra Revenue API
  slug: boundra-io-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boundra-io/openapi/boundra-io-revenue-api-openapi.yml
- filename: boundra-io-verdict-key-api-openapi.yml
  format: yaml
  label: Boundra Verdict Key API
  slug: boundra-io-verdict-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boundra-io/openapi/boundra-io-verdict-key-api-openapi.yml
- filename: boundra-io-well-known-api-openapi.yml
  format: yaml
  label: Boundra .well Known API
  slug: boundra-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boundra-io/openapi/boundra-io-well-known-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Boundra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Boundra declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Boundra
provider_slug: boundra-io
scheme_count: 4
schemes:
- applies_to:
  - eval_semantic_evaluate_semantic_post
  description: After 100 free semantic evaluations per agent the endpoint answers 402 and is paid $0.003 USDC per call over x402 (Base mainnet, Coinbase CDP facilitator).
  name: x402 payment
  type: payment
- applies_to:
  - settle_evaluation_evaluations__evaluation_id__settle_post
  - release_evaluation_evaluations__evaluation_id__release_post
  description: Private token returned with a hosted ALLOW; SHA-256 hashed at rest and never written to audit logs or credentials.
  field: reservation_token
  in: body
  name: reservation capability token
  type: bearer-capability
- applies_to:
  - set_policy
  - revoke_policy
  description: Policy documents and revocations must be signed by the owner wallet (EIP-191); agents get read-only access.
  name: owner EIP-191 signature
  type: signature
- applies_to:
  - evaluate_payment
  description: An ASK verdict returns a challenge bound to the exact intent; the owner signs it (boundra-approve) and the agent retries with the approval_token. Forged, rebound or replayed tokens are rejected.
  field: approval_token
  name: approval token
  type: signature
slug: boundra-io-authentication
source_filename: boundra-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Boundra authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://github.com/gobeyondfj-cmd/boundra#readme\ndocs: https://github.com/gobeyondfj-cmd/boundra/blob/main/docs/INTEGRATION.md\nsummary: No API keys or accounts. The OpenAPI declares no securitySchemes; \"No accounts, no dashboards — your wallet key is your identity.\" Authority is carried by signatures and tokens inside requests, and the paid tier is gated by x402 payment.\nschemes:\n- name: x402 payment\n  type: payment\n  applies_to: [eval_semantic_evaluate_semantic_post]\n  description: After 100 free semantic evaluations per agent the endpoint answers 402 and is paid $0.003 USDC per call over x402 (Base mainnet, Coinbase CDP facilitator).\n- name: reservation capability token\n  type: bearer-capability\n  in: body\n  field: reservation_token\n  applies_to: [settle_evaluation_evaluations__evaluation_id__settle_post, release_evaluation_evaluations__evaluation_id__release_post]\n  description:\
  \ Private token returned with a hosted ALLOW; SHA-256 hashed at rest and never written to audit logs or credentials.\n- name: owner EIP-191 signature\n  type: signature\n  applies_to: [set_policy, revoke_policy]\n  description: Policy documents and revocations must be signed by the owner wallet (EIP-191); agents get read-only access.\n- name: approval token\n  type: signature\n  field: approval_token\n  applies_to: [evaluate_payment]\n  description: An ASK verdict returns a challenge bound to the exact intent; the owner signs it (boundra-approve) and the agent retries with the approval_token. Forged, rebound or replayed tokens are rejected.\n"
source_yaml_url: https://artifacts.apis.io/boundra-io/authentication/boundra-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Payments
- AI Agents
- Agentic Payments
- x402
- MCP
- Policy
- Authorization
- Open Source
---
