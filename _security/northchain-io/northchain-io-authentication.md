---
anonymous_access: false
api_key_in: []
api_specs:
- filename: northchain-io-branding-api-openapi.yml
  format: yaml
  label: NorthChain Branding API
  slug: northchain-io-branding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northchain-io/openapi/northchain-io-branding-api-openapi.yml
- filename: northchain-io-documents-api-openapi.yml
  format: yaml
  label: NorthChain Documents API
  slug: northchain-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northchain-io/openapi/northchain-io-documents-api-openapi.yml
- filename: northchain-io-packets-api-openapi.yml
  format: yaml
  label: NorthChain Packets API
  slug: northchain-io-packets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northchain-io/openapi/northchain-io-packets-api-openapi.yml
- filename: northchain-io-seal-keys-api-openapi.yml
  format: yaml
  label: NorthChain Seal Keys API
  slug: northchain-io-seal-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northchain-io/openapi/northchain-io-seal-keys-api-openapi.yml
- filename: northchain-io-templates-api-openapi.yml
  format: yaml
  label: NorthChain Templates API
  slug: northchain-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northchain-io/openapi/northchain-io-templates-api-openapi.yml
- filename: northchain-io-verify-api-openapi.yml
  format: yaml
  label: NorthChain Verify API
  slug: northchain-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northchain-io/openapi/northchain-io-verify-api-openapi.yml
- filename: northchain-io-webhooks-api-openapi.yml
  format: yaml
  label: NorthChain Webhooks API
  slug: northchain-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northchain-io/openapi/northchain-io-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: NorthChain Authentication
name_suffix: Authentication
oauth_flows: []
overview: NorthChain secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: NorthChain
provider_slug: northchain-io
scheme_count: 1
schemes:
- description: 'API key created on the API keys page of the web app: ss_live_… for real documents, ss_test_… for test documents with simulated BankID.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/northchain-io-openapi.yml
  type: http
slug: northchain-io-authentication
source_filename: northchain-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/northchain-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'API key created on the API keys page of the web app: ss_live_… for real documents,\n    ss_test_… for test documents with simulated BankID.'\n  sources:\n  - openapi/northchain-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/northchain-io/authentication/northchain-io-authentication.yml
summary_line: http · 1 scheme
tags:
- E-Signature
- eIDAS
- PDF
- AI Agents
- MCP
- BankID
- Sweden
- Webhook
---
