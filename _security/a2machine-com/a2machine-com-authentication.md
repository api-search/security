---
anonymous_access: true
api_key_in: []
api_specs:
- filename: a2machine-com-machines-api-openapi.yml
  format: yaml
  label: A2 Machine Machines API
  slug: a2machine-com-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2machine-com/openapi/a2machine-com-machines-api-openapi.yml
- filename: a2machine-com-rfq-api-openapi.yml
  format: yaml
  label: A2 Machine Rfq API
  slug: a2machine-com-rfq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2machine-com/openapi/a2machine-com-rfq-api-openapi.yml
- filename: a2machine-com-sourcing-now-api-openapi.yml
  format: yaml
  label: A2 Machine Sourcing Now API
  slug: a2machine-com-sourcing-now-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2machine-com/openapi/a2machine-com-sourcing-now-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: A2 Machine Authentication
name_suffix: Authentication
oauth_flows: []
overview: A2 Machine declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: A2 Machine
provider_slug: a2machine-com
scheme_count: 2
schemes:
- applies_to:
  - searchWsmStock
  - getWsmMachineDetails
  - listSourcingNow
  - submitRfq
  - MCP tools
  - A2A public skills
  evidence: '"02 — Public Skills (No Auth Required)" (https://a2machine.com/agents); Poppy manifest auth type none (https://a2machine.com/.well-known/poppy.json)'
  name: none
  type: none
- applies_to:
  - GetExtendedAgentCard
  - register_machine_inquiry
  evidence: 'Agent card securitySchemes.partnerApiKey (https://a2machine.com/.well-known/agent-card.json): "Verified B2B partner API key required for GetExtendedAgentCard and register_machine_inquiry."'
  header: X-API-Key
  in: header
  name: partnerApiKey
  onboarding: Request a partner key by email to marcin@a2machine.com or via https://a2machine.com/contact
  type: apiKey
slug: a2machine-com-authentication
source_filename: a2machine-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: A2 Machine authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://a2machine.com/agents\ndocs: https://a2machine.com/agents\nschemes:\n- name: none\n  type: none\n  applies_to: [searchWsmStock, getWsmMachineDetails, listSourcingNow, submitRfq, MCP tools, A2A public skills]\n  evidence: '\"02 — Public Skills (No Auth Required)\" (https://a2machine.com/agents); Poppy manifest auth type none (https://a2machine.com/.well-known/poppy.json)'\n- name: partnerApiKey\n  type: apiKey\n  in: header\n  header: X-API-Key\n  applies_to: [GetExtendedAgentCard, register_machine_inquiry]\n  evidence: 'Agent card securitySchemes.partnerApiKey (https://a2machine.com/.well-known/agent-card.json): \"Verified B2B partner API key required for GetExtendedAgentCard and register_machine_inquiry.\"'\n  onboarding: Request a partner key by email to marcin@a2machine.com or via https://a2machine.com/contact\nnote: The OpenAPI (https://agent.a2machine.com/openapi.json) declares no\
  \ securitySchemes, consistent with the public no-auth REST surface.\n"
source_yaml_url: https://artifacts.apis.io/a2machine-com/authentication/a2machine-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Industrial Machinery
- Procurement
- Sourcing
- A2A
- MCP
- Marketplace
- Manufacturing
---
