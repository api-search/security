---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Phia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Phia declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Phia
provider_slug: gophia-com
scheme_count: 1
schemes:
- applies_to:
  - POST /resaleInsights
  - GET /creditsSummary
  description: All API endpoints require Bearer token authentication. Tokens are passed as a header.
  format: 'Authorization: Bearer YOUR_TOKEN'
  header: Authorization
  in: header
  name: bearerAuth
  scheme: bearer
  type: http
slug: gophia-com-authentication
source_filename: gophia-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.phia.com/api-reference/introduction.md\ndocs: https://docs.phia.com/api-reference/introduction\nname: Phia authentication\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_TOKEN'\n  description: All API endpoints require Bearer token authentication. Tokens are passed as a header.\n  applies_to:\n  - POST /resaleInsights\n  - GET /creditsSummary\nnote: The docs do not say how a token is obtained (no signup, key console or OAuth flow is documented). No OpenAPI is\n  published (llms.txt links api-reference/openapi.json, which returns 404).\n"
source_yaml_url: https://artifacts.apis.io/gophia-com/authentication/gophia-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Shopping
- E-Commerce
- Price Comparison
- Artificial Intelligence
- Browser Extension
- Resale
- Fashion
---
