---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: NegoAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: NegoAI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: NegoAI
provider_slug: negoai-space
scheme_count: 1
schemes:
- evidence: https://negoai.space/#agents
  in: unknown
  issuance: manual, by email to hello@negoai.space
  name: NegoAI API key
  note: Key placement (header name or field) is not published.
  type: apiKey
slug: negoai-space-authentication
source_filename: negoai-space-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://negoai.space/\n- https://negoai.space/.well-known/agent-card.json\ndocs: https://negoai.space/#agents\nsummary: >-\n  The NegoAI site says calling agents use an API key issued by NegoAI on request (\"Keys are issued by\n  NegoAI — email hello@negoai.space to request one\"), and credits are bought against that key. The\n  published A2A Agent Card declares no securitySchemes (security: [] and securitySchemes: {}), so the\n  machine-readable card and the prose disagree; the header or parameter carrying the key is not documented.\nschemes:\n- type: apiKey\n  name: NegoAI API key\n  in: unknown\n  issuance: manual, by email to hello@negoai.space\n  evidence: https://negoai.space/#agents\n  note: Key placement (header name or field) is not published.\n"
source_yaml_url: https://artifacts.apis.io/negoai-space/authentication/negoai-space-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- A2A
- Negotiation
- E-Commerce
- Price Comparison
- Group Buying
- Marketplace
---
