---
anonymous_access: false
api_key_in: []
api_specs:
- filename: makebook-xyz-api-openapi.json
  format: json
  label: MakeBook API Platform API
  slug: makebook-api-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makebook-xyz/openapi/_original/makebook-xyz-api-openapi.json
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MakeBook Authentication
name_suffix: Authentication
oauth_flows: []
overview: MakeBook declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MakeBook
provider_slug: makebook-xyz
scheme_count: 1
schemes:
- evidence: '"Authorization": "Bearer ${MAKEBOOK_API_KEY}"'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
slug: makebook-xyz-authentication
source_filename: makebook-xyz-authentication.yml
source_heading: Authentication Profile
source_url: https://makebook.xyz/docs/agent-kit/
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://makebook.xyz/docs/agent-kit/\nsources:\n- https://makebook.xyz/docs/agent-kit/\n- https://makebook.xyz/docs/signing-key/\n- https://makebook.xyz/zh/docs/signing-key/\n- https://makebook.xyz/zh-hant/docs/signing-key/\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: '\"Authorization\": \"Bearer ${MAKEBOOK_API_KEY}\"'\n  location: header\n  header: Authorization\ndocs: https://makebook.xyz/docs/agent-kit/\n"
source_yaml_url: https://artifacts.apis.io/makebook-xyz/authentication/makebook-xyz-authentication.yml
summary_line: 1 scheme
tags:
- Payments
- Marketplace
- Inspection
- AI Agents
- Fulfilment credit
- Commerce
---
