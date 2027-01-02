---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pressmark-dev-auth-api-openapi.yml
  format: yaml
  label: Pressmark Auth API
  slug: pressmark-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-auth-api-openapi.yml
- filename: pressmark-dev-copilot-api-openapi.yml
  format: yaml
  label: Pressmark Copilot API
  slug: pressmark-dev-copilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-copilot-api-openapi.yml
- filename: pressmark-dev-feedback-api-openapi.yml
  format: yaml
  label: Pressmark Feedback API
  slug: pressmark-dev-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-feedback-api-openapi.yml
- filename: pressmark-dev-generate-api-openapi.yml
  format: yaml
  label: Pressmark Generate API
  slug: pressmark-dev-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-generate-api-openapi.yml
- filename: pressmark-dev-lifecycle-api-openapi.yml
  format: yaml
  label: Pressmark Lifecycle API
  slug: pressmark-dev-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-lifecycle-api-openapi.yml
- filename: pressmark-dev-preview-api-openapi.yml
  format: yaml
  label: Pressmark Preview API
  slug: pressmark-dev-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-preview-api-openapi.yml
- filename: pressmark-dev-pricing-api-openapi.yml
  format: yaml
  label: Pressmark Pricing API
  slug: pressmark-dev-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-pricing-api-openapi.yml
auth_types:
- http
- oauth2
- none
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pressmark Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Pressmark secures its APIs with http, oauth2, and none across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Pressmark
provider_slug: pressmark-dev
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: ChatGPT user delegation session token
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/pressmark-dev-openapi.yml
  type: http
- description: Sign in with ChatGPT to delegate AI Copilot generation and OCR to your ChatGPT Plus/Pro/Team subscription quota.
  flows:
  - authorizationUrl: https://auth.openai.com/api/accounts/authorize
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://auth.openai.com/api/accounts/oauth/token
  name: chatgpt_oauth
  sources:
  - openapi/pressmark-dev-openapi.yml
  type: oauth2
slug: pressmark-dev-authentication
source_filename: pressmark-dev-authentication.yml
source_heading: Authentication Profile
source_url: openapi/pressmark-dev-openapi.yml
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://pressmark.dev/docs\nsources:\n- openapi/pressmark-dev-openapi.yml\n- https://pressmark.dev/docs\n- https://pressmark.dev/pricing\n- https://github.com/mooshee/pressmark/blob/master/RELEASE_NOTES.md\ndocs: https://pressmark.dev/docs\nsummary:\n  types:\n  - http\n  - oauth2\n  - none\n  oauth2_flows:\n  - authorizationCode\n  anonymous_access: true\nanonymous:\n  description: 'Docs: \"Endpoint: https://pressmark.dev/mcp (no API key or OAuth required for guest generation)\". The REST docs call it \"zero setup keys\". The global security in the contract includes an empty requirement ({}), so auth is optional.'\napi_keys:\n  description: 'The pricing page lists \"Direct REST API Key Access\" under Business Studio. Release 1.4.0 added \"SHA-256 `api_keys` validation\". The contract declares no apiKey securityScheme, and no docs page explains how to send the key.'\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n\
  \  bearerFormat: JWT\n  description: ChatGPT user delegation session token\n  sources:\n  - openapi/pressmark-dev-openapi.yml\n- name: chatgpt_oauth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.openai.com/api/accounts/authorize\n    tokenUrl: https://auth.openai.com/api/accounts/oauth/token\n    scopes: 4\n  description: Sign in with ChatGPT to delegate AI Copilot generation and OCR to your ChatGPT Plus/Pro/Team subscription quota.\n  sources:\n  - openapi/pressmark-dev-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pressmark-dev/authentication/pressmark-dev-authentication.yml
summary_line: http/oauth2/none · 2 schemes
tags:
- Company
- PDF Generation
- Documents
- Invoicing
- Contracts
- Real Estate
- MCP
- AI Agents
---
