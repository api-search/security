---
anonymous_access: true
api_key_in: []
api_specs:
- filename: allthepossibles-com-designcheck-openapi-generated.yml
  format: yaml
  label: Design Check API
  slug: designcheck
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allthepossibles-com/openapi/_ae-authored/allthepossibles-com-designcheck-openapi-generated.yml
- filename: allthepossibles-com-designers-openapi-generated.yml
  format: yaml
  label: Designers API
  slug: designers
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allthepossibles-com/openapi/_ae-authored/allthepossibles-com-designers-openapi-generated.yml
- filename: allthepossibles-com-preflight-openapi-generated.yml
  format: yaml
  label: Preflight API
  slug: preflight
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allthepossibles-com/openapi/_ae-authored/allthepossibles-com-preflight-openapi-generated.yml
- filename: allthepossibles-com-toolbox-openapi-generated.yml
  format: yaml
  label: Toolbox API
  slug: toolbox
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allthepossibles-com/openapi/_ae-authored/allthepossibles-com-toolbox-openapi-generated.yml
- filename: allthepossibles-com-pulse-openapi-generated.yml
  format: yaml
  label: Pulse API
  slug: pulse
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allthepossibles-com/openapi/_ae-authored/allthepossibles-com-pulse-openapi-generated.yml
- filename: allthepossibles-com-verdict-openapi-generated.yml
  format: yaml
  label: Verdict API
  slug: verdict
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allthepossibles-com/openapi/_ae-authored/allthepossibles-com-verdict-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: All the Possibles Authentication
name_suffix: Authentication
oauth_flows: []
overview: All the Possibles declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: All the Possibles
provider_slug: allthepossibles-com
scheme_count: 5
schemes:
- description: Free tier, no key, per-IP limits
  name: none
  type: none
- header: Authorization
  key_prefixes:
    Preflight: pf_
    Toolbox: tb_
    Verdict: vd_
  name: bearer
  quote: 'Pass it as Authorization: Bearer tb_... on any route, including /mcp .'
  scheme: bearer
  type: http
- header: x-api-key
  in: header
  name: x-api-key
  products:
  - Toolbox
  - Preflight
  - Verdict
  type: apiKey
- in: query
  name: key-query
  note: for apps that cannot send headers; docs warn a key in a URL can land in client logs
  param: key
  products:
  - Toolbox
  - Preflight
  - Verdict
  type: apiKey
- header: x-anthropic-key
  in: header
  name: x-anthropic-key
  note: bring-your-own model key, used for that one request and never stored
  products:
  - Design Check
  - Verdict
  type: apiKey
slug: allthepossibles-com-authentication
source_filename: allthepossibles-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://toolbox.allthepossibles.com/docs\ndocs: https://toolbox.allthepossibles.com/docs\nsummary: 'Free tier on every product needs no credentials and is rate-limited per caller IP. Paid Basic/Pro keys (bought through\n  a human Stripe checkout and emailed once) are sent as Authorization: Bearer on REST routes and the MCP connection; Toolbox,\n  Preflight and Verdict also read x-api-key or ?key=. Verdict and Design Check accept a bring-your-own Anthropic key in x-anthropic-key.'\nschemes:\n- name: none\n  type: none\n  description: Free tier, no key, per-IP limits\n- name: bearer\n  type: http\n  scheme: bearer\n  header: Authorization\n  key_prefixes:\n    Toolbox: tb_\n    Preflight: pf_\n    Verdict: vd_\n  quote: 'Pass it as Authorization: Bearer tb_... on any route, including /mcp .'\n- name: x-api-key\n  type: apiKey\n  in: header\n  header: x-api-key\n  products:\n  - Toolbox\n  - Preflight\n  - Verdict\n- name: key-query\n\
  \  type: apiKey\n  in: query\n  param: key\n  products:\n  - Toolbox\n  - Preflight\n  - Verdict\n  note: for apps that cannot send headers; docs warn a key in a URL can land in client logs\n- name: x-anthropic-key\n  type: apiKey\n  in: header\n  header: x-anthropic-key\n  products:\n  - Design Check\n  - Verdict\n  note: bring-your-own model key, used for that one request and never stored\ndocs_pages:\n- https://designcheck.allthepossibles.com/docs\n- https://preflight.allthepossibles.com/docs\n- https://toolbox.allthepossibles.com/docs\n- https://verdict.allthepossibles.com/docs\n- https://pulse.allthepossibles.com/docs\n- https://designers.allthepossibles.com/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/allthepossibles-com/authentication/allthepossibles-com-authentication.yml
summary_line: 5 schemes
tags:
- Company
- MCP
- Accessibility
- Design
- Developer Tools
- Security
- Web Performance
- AI Agents
---
