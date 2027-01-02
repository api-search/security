---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sphinxhq-com-cases-api-openapi.yml
  format: yaml
  label: Sphinx Cases API
  slug: sphinxhq-com-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-cases-api-openapi.yml
- filename: sphinxhq-com-checks-api-openapi.yml
  format: yaml
  label: Sphinx Checks API
  slug: sphinxhq-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-checks-api-openapi.yml
- filename: sphinxhq-com-customers-api-openapi.yml
  format: yaml
  label: Sphinx Customers API
  slug: sphinxhq-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-customers-api-openapi.yml
- filename: sphinxhq-com-documents-api-openapi.yml
  format: yaml
  label: Sphinx Documents API
  slug: sphinxhq-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-documents-api-openapi.yml
- filename: sphinxhq-com-events-api-openapi.yml
  format: yaml
  label: Sphinx Events API
  slug: sphinxhq-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-events-api-openapi.yml
- filename: sphinxhq-com-oauth-api-openapi.yml
  format: yaml
  label: Sphinx OAuth API
  slug: sphinxhq-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-oauth-api-openapi.yml
auth_types:
- http
- oauth2-client-credentials
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sphinx Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sphinx secures its APIs with http and oauth2-client-credentials across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Sphinx
provider_slug: sphinxhq-com
scheme_count: 1
schemes:
- description: OAuth2 access token obtained from POST /api/oauth/token/ using client credentials.
  header: 'Authorization: Bearer <token>'
  name: OAuthToken
  scheme: bearer
  sources:
  - openapi/sphinxhq-com-openapi.yml
  - https://docs.sphinxhq.com/index.md
  type: http
slug: sphinxhq-com-authentication
source_filename: sphinxhq-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://docs.sphinxhq.com/api-reference/oauth/get-access-token.md\ndocs: https://docs.sphinxhq.com/api-reference/oauth/get-access-token\nsummary:\n  types:\n  - http\n  - oauth2-client-credentials\nschemes:\n- name: OAuthToken\n  type: http\n  scheme: bearer\n  description: OAuth2 access token obtained from POST /api/oauth/token/ using client credentials.\n  header: 'Authorization: Bearer <token>'\n  sources:\n  - openapi/sphinxhq-com-openapi.yml\n  - https://docs.sphinxhq.com/index.md\ntoken_endpoint:\n  operationId: oauth_token_create\n  path: /api/oauth/token/\n  grant_type: client_credentials\n  request_content_types:\n  - application/json\n  - application/x-www-form-urlencoded\n  - multipart/form-data\n  description: 'Exchange client_id + client_secret for a short-lived Bearer access token. Use the returned `access_token` in the `Authorization: Bearer <token>` header for all other endpoints.'\n  response_fields:\n  - access_token\n\
  \  - expires_in\ncredentials:\n  issued_from: dashboard (Organisation → API Credentials)\n  fields:\n  - client_id\n  - client_secret\n  source: https://docs.sphinxhq.com/index.md\nnote: 'The OpenAPI info.description says to send `Authorization: Token <YOUR_API_KEY>`, while the Quickstart and the token endpoint describe `Authorization: Bearer <token>`; the docs are inconsistent and Bearer is the documented OAuth flow. No scopes are documented. Token lifetime is returned as expires_in; no fixed value is published. Not called by this pass.'\n"
source_yaml_url: https://artifacts.apis.io/sphinxhq-com/authentication/sphinxhq-com-authentication.yml
summary_line: http/oauth2-client-credentials · 1 scheme
tags:
- Company
- Compliance
- Financial Crime
- KYC
- KYB
- AI Agents
- Fintech
- Sanctions Screening
- Fraud Prevention
---
