---
anonymous_access: false
api_key_in: []
api_specs:
- filename: customerly-io-companies-api-openapi.yml
  format: yaml
  label: Customerly Companies API
  slug: customerly-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-companies-api-openapi.yml
- filename: customerly-io-contacts-api-openapi.yml
  format: yaml
  label: Customerly Contacts API
  slug: customerly-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-contacts-api-openapi.yml
- filename: customerly-io-conversations-api-openapi.yml
  format: yaml
  label: Customerly Conversations API
  slug: customerly-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-conversations-api-openapi.yml
- filename: customerly-io-documents-api-openapi.yml
  format: yaml
  label: Customerly Documents API
  slug: customerly-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-documents-api-openapi.yml
- filename: customerly-io-knowledge-base-api-openapi.yml
  format: yaml
  label: Customerly Knowledge Base API
  slug: customerly-io-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-knowledge-base-api-openapi.yml
- filename: customerly-io-me-api-openapi.yml
  format: yaml
  label: Customerly Me API
  slug: customerly-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-me-api-openapi.yml
- filename: customerly-io-messages-api-openapi.yml
  format: yaml
  label: Customerly Messages API
  slug: customerly-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-messages-api-openapi.yml
- filename: customerly-io-segments-api-openapi.yml
  format: yaml
  label: Customerly Segments API
  slug: customerly-io-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-segments-api-openapi.yml
- filename: customerly-io-tags-api-openapi.yml
  format: yaml
  label: Customerly Tags API
  slug: customerly-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-tags-api-openapi.yml
- filename: customerly-io-webhooks-api-openapi.yml
  format: yaml
  label: Customerly Webhooks API
  slug: customerly-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-webhooks-api-openapi.yml
- filename: customerly-io-whats-app-api-openapi.yml
  format: yaml
  label: Customerly Whats App API
  slug: customerly-io-whats-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-whats-app-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Customerly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Customerly secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Customerly
provider_slug: customerly-io
scheme_count: 1
schemes:
- name: Bearer
  scheme: bearer
  sources:
  - openapi/customerly-io-openapi.yml
  type: http
slug: customerly-io-authentication
source_filename: customerly-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://customerly.readme.io/reference/intro-to-the-customerly-api\n- https://docs.customerly.io/en/articles/15223-how-to-obtain-your-api-access-token-in-customerly\nsummary:\n  types:\n  - http\nschemes:\n- name: Bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/customerly-io-openapi.yml\ndocs: https://docs.customerly.io/en/articles/15223-how-to-obtain-your-api-access-token-in-customerly\ntoken_management:\n  where: Settings > Developers > Customerly API > Create access token\n  expiration_options: 30, 60, 90 or 365 days, a custom date or no expiration\n  permissions: set per token; a token can't be granted more access than you have\n  shown_once: true\n  revocation: delete the token (trash icon on its row); API-created webhooks are deleted when the token that subscribed them is revoked\nmcp:\n  endpoint: https://mcp.customerly.io/mcp\n  schemes:\n  - OAuth 2.0 authorization code + PKCE S256 with dynamic client\
  \ registration\n  - 'API access token as Authorization: Bearer (Claude Code)'\n"
source_yaml_url: https://artifacts.apis.io/customerly-io/authentication/customerly-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Customer Service
- Help Desk
- Live Chat
- AI Agents
- Software-as-a-Service
- MCP
---
