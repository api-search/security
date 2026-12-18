---
anonymous_access: true
api_key_in: []
api_specs:
- filename: bramante-acp-api-openapi.yml
  format: yaml
  label: Bramante Biologics Acp API
  slug: bramante-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bramante/openapi/bramante-acp-api-openapi.yml
- filename: bramante-agent-feedback-api-openapi.yml
  format: yaml
  label: Bramante Biologics Agent Feedback API
  slug: bramante-agent-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bramante/openapi/bramante-agent-feedback-api-openapi.yml
- filename: bramante-catalog-api-openapi.yml
  format: yaml
  label: Bramante Biologics Catalog API
  slug: bramante-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bramante/openapi/bramante-catalog-api-openapi.yml
- filename: bramante-mcp-api-openapi.yml
  format: yaml
  label: Bramante Biologics MCP API
  slug: bramante-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bramante/openapi/bramante-mcp-api-openapi.yml
- filename: bramante-product-requests-api-openapi.yml
  format: yaml
  label: Bramante Biologics Product Requests API
  slug: bramante-product-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bramante/openapi/bramante-product-requests-api-openapi.yml
- filename: bramante-support-api-openapi.yml
  format: yaml
  label: Bramante Biologics Support API
  slug: bramante-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bramante/openapi/bramante-support-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Bramante Biologics Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bramante Biologics declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Bramante Biologics
provider_slug: bramante
scheme_count: 4
schemes:
- applies_to: Direct MCP ordering (prepare_order, place_order) charging the customer's saved Stripe card (off-session) or approved Net-30 terms
  evidence: 'Direct MCP ordering supports Personal Ordering Keys (Authorization: Bearer brm_ord_... from /account/)'
  format: 'Authorization: Bearer brm_ord_<customer_id>.<secret> (Personal Ordering Key from /account/)'
  header: Authorization
  in: header
  issued_at: https://bramantebio.com/account/
  key_prefix: brm_ord_
  name: personal-ordering-key
  scheme: bearer
  type: http
- applies_to: Direct ordering
  evidence: Signed-in browser session cookie
  in: cookie
  name: browser-session
  type: apiKey
- applies_to: MCP place_order and /api/acp/checkout_sessions (Stripe Agentic Commerce Protocol)
  evidence: Stripe Agentic Commerce Protocol (ACP) checkout sessions accept Stripe Shared Payment Tokens (spt_...).
  key_prefix: spt_
  name: stripe-shared-payment-token
  type: payment-token
- applies_to: Catalog discovery, search, live pricing, CoA lookup, product requests, agent feedback, browser checkout handoff links
  evidence: Catalog discovery, search (?q=...), live pricing, CoA lookup, product requests, and browser checkout handoff links require no auth.
  name: none
  type: none
slug: bramante-authentication
source_filename: bramante-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: searched\nsource: https://bramantebio.com/agents.txt\ndocs: https://bramantebio.com/agents.txt\ndocs_also:\n- https://bramantebio.com/api/mcp\n- https://bramantebio.com/llms.txt\nnote: The OpenAPI (openapi/bramante-openapi.yml, v1.1.0) declares no securitySchemes. Auth is documented\n  only in agents.txt and the MCP descriptor at GET /api/mcp. Catalog discovery, search, pricing, CoA lookup,\n  product requests and agent feedback are unauthenticated; only direct ordering requires a credential.\nschemes:\n- name: personal-ordering-key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer brm_ord_<customer_id>.<secret> (Personal Ordering Key from /account/)'\n  key_prefix: brm_ord_\n  issued_at: https://bramantebio.com/account/\n  applies_to: Direct MCP ordering (prepare_order, place_order) charging the customer's saved Stripe card (off-session) or approved Net-30 terms\n  evidence: 'Direct MCP\
  \ ordering supports Personal Ordering Keys (Authorization: Bearer brm_ord_... from /account/)'\n- name: browser-session\n  type: apiKey\n  in: cookie\n  applies_to: Direct ordering\n  evidence: Signed-in browser session cookie\n- name: stripe-shared-payment-token\n  type: payment-token\n  key_prefix: spt_\n  applies_to: MCP place_order and /api/acp/checkout_sessions (Stripe Agentic Commerce Protocol)\n  evidence: Stripe Agentic Commerce Protocol (ACP) checkout sessions accept Stripe Shared Payment Tokens (spt_...).\n- name: none\n  type: none\n  applies_to: Catalog discovery, search, live pricing, CoA lookup, product requests, agent feedback, browser checkout handoff links\n  evidence: Catalog discovery, search (?q=...), live pricing, CoA lookup, product requests, and browser checkout handoff links require no auth.\n"
source_yaml_url: https://artifacts.apis.io/bramante/authentication/bramante-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Biotechnology
- Life Sciences
- Lab Reagents
- Cell Culture Media
- E-Commerce
- AI Agents
---
