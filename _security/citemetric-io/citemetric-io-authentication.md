---
anonymous_access: false
api_key_in: []
api_specs:
- filename: citemetric-io-openapi-generated.yml
  format: yaml
  label: Citemetric REST API
  slug: citemetric-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citemetric-io/openapi/_ae-authored/citemetric-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Citemetric Authentication
name_suffix: Authentication
oauth_flows: []
overview: Citemetric declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Citemetric
provider_slug: citemetric-io
scheme_count: 1
schemes:
- applies_to:
  - https://app.citemetric.io/api/v1
  - https://app.citemetric.io/mcp
  description: 'It starts with cm_ and is shown only once: Citemetric keeps only a fingerprint of it.'
  format: Bearer cm_…
  header: Authorization
  in: header
  key_prefix: cm_
  name: bearerKey
  plan_gate: The API and the MCP server are part of the Pro and Agency plans
  provisioning: 'One key per tool: you can revoke one without touching the others.'
  scheme: bearer
  type: http
slug: citemetric-io-authentication
source_filename: citemetric-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://citemetric.io/en/api.html#cle\ndocs: https://citemetric.io/en/api.html#cle\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer cm_…\n  key_prefix: cm_\n  applies_to:\n  - https://app.citemetric.io/api/v1\n  - https://app.citemetric.io/mcp\n  description: 'It starts with cm_ and is shown only once: Citemetric keeps only a fingerprint of it.'\n  provisioning: 'One key per tool: you can revoke one without touching the others.'\n  plan_gate: The API and the MCP server are part of the Pro and Agency plans\noauth: false\nnote: No OAuth flow is documented; one static Bearer key per tool, created in the app.\n"
source_yaml_url: https://artifacts.apis.io/citemetric-io/authentication/citemetric-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Geo
- Generative Engine Optimization
- AI Visibility
- SEO
- Content Scoring
- MCP
- Brand Monitoring
---
