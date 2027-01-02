---
anonymous_access: true
api_key_in: []
api_specs:
- filename: handflow-io-openapi-generated.yml
  format: yaml
  label: Handflow Requests API
  slug: handflow-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handflow-io/openapi/_ae-authored/handflow-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Handflow Authentication
name_suffix: Authentication
oauth_flows: []
overview: Handflow declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Handflow
provider_slug: handflow-io
scheme_count: 1
schemes:
- applies_to:
  - POST https://handflow.io/api/requests
  - POST https://handflow.io/api/workers
  - https://handflow.io/mcp
  note: 'Docs show only Content-Type: application/json; no credential. MCP initialize/tools/list answered anonymously (probed 2026-12-25). Orders are approved by a person through an emailed Stripe payment link.'
  type: none
slug: handflow-io-authentication
source_filename: handflow-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Handflow authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource:\n- https://handflow.io/llms.txt\n- https://handflow.io/\ndocs: https://handflow.io/llms.txt\nschemes:\n- type: none\n  applies_to:\n  - POST https://handflow.io/api/requests\n  - POST https://handflow.io/api/workers\n  - https://handflow.io/mcp\n  note: 'Docs show only Content-Type: application/json; no credential. MCP initialize/tools/list answered anonymously (probed 2026-12-25). Orders are approved by a person through an emailed Stripe payment\n    link.'\nsummary: Unauthenticated submission endpoints; approval and payment happen out of band by email.\n"
source_yaml_url: https://artifacts.apis.io/handflow-io/authentication/handflow-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Gig Economy
- Task Marketplace
- Local Services
- AI Agents
- MCP
- Errands
- Delivery
---
