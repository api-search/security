---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: sendafax-ai-coverage-api-openapi.yml
  format: yaml
  label: SendaFax.ai Coverage API
  slug: sendafax-ai-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendafax-ai/openapi/sendafax-ai-coverage-api-openapi.yml
- filename: sendafax-ai-faxes-api-openapi.yml
  format: yaml
  label: SendaFax.ai Faxes API
  slug: sendafax-ai-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendafax-ai/openapi/sendafax-ai-faxes-api-openapi.yml
- filename: sendafax-ai-invoices-api-openapi.yml
  format: yaml
  label: SendaFax.ai Invoices API
  slug: sendafax-ai-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendafax-ai/openapi/sendafax-ai-invoices-api-openapi.yml
- filename: sendafax-ai-mcp-api-openapi.yml
  format: yaml
  label: SendaFax.ai MCP API
  slug: sendafax-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendafax-ai/openapi/sendafax-ai-mcp-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: SendaFax.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: SendaFax.ai secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SendaFax.ai
provider_slug: sendafax-ai
scheme_count: 2
schemes:
- in: cookie
  name: SessionCookie
  parameter: authjs.session-token
  sources:
  - openapi/openapi.yaml
  - openapi/sendafax-ai-openapi.yml
  type: apiKey
- name: BearerToken
  scheme: bearer
  sources:
  - openapi/openapi.yaml
  - openapi/sendafax-ai-openapi.yml
  type: http
slug: sendafax-ai-authentication
source_filename: sendafax-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/openapi.yaml, openapi/sendafax-ai-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: SessionCookie\n  type: apiKey\n  in: cookie\n  parameter: authjs.session-token\n  sources:\n  - openapi/openapi.yaml\n  - openapi/sendafax-ai-openapi.yml\n- name: BearerToken\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/openapi.yaml\n  - openapi/sendafax-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/sendafax-ai/authentication/sendafax-ai-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Fax
- Artificial Intelligence
- Payments
- Messaging
---
