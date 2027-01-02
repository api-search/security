---
anonymous_access: true
api_key_in: []
api_specs:
- filename: datalighthouse-dev-ask-api-openapi.yml
  format: yaml
  label: Data Lighthouse Ask API
  slug: datalighthouse-dev-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datalighthouse-dev/openapi/datalighthouse-dev-ask-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Data Lighthouse Authentication
name_suffix: Authentication
oauth_flows: []
overview: Data Lighthouse declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Data Lighthouse
provider_slug: datalighthouse-dev
scheme_count: 1
schemes:
- applies_to:
  - https://datalighthouse.dev/ask
  - https://datalighthouse.dev/mcp
  - https://datalighthouse.dev/mcp/docs
  description: Public anonymous access. The developers page states "These endpoints are public and read-only. There is no API key, no OAuth client, and no call that charges a card or invites a GitHub account."
  type: none
slug: datalighthouse-dev-authentication
source_filename: datalighthouse-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://datalighthouse.dev/developers\ndocs: https://datalighthouse.dev/developers\nschemes:\n- type: none\n  description: Public anonymous access. The developers page states \"These endpoints are public and read-only. There is no API key, no OAuth client, and no call that charges a card or invites a GitHub account.\"\n  applies_to:\n  - https://datalighthouse.dev/ask\n  - https://datalighthouse.dev/mcp\n  - https://datalighthouse.dev/mcp/docs\nnote: The OpenAPI declares no securitySchemes, consistent with the docs. Checkout (https://datalighthouse.dev/checkout) is a browser step after GitHub sign-in and is not part of the API surface.\n"
source_yaml_url: https://artifacts.apis.io/datalighthouse-dev/authentication/datalighthouse-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Analytics
- SaaS Metrics
- Dashboards
- Next.js
- MCP
- NLWeb
- Stripe
---
