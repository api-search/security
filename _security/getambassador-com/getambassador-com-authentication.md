---
anonymous_access: false
api_key_in: []
api_specs:
- filename: getambassador-com-json-api-openapi.yml
  format: yaml
  label: Ambassador JSON API
  slug: getambassador-com-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getambassador-com/openapi/getambassador-com-json-api-openapi.yml
- filename: getambassador-com-oauth-api-openapi.yml
  format: yaml
  label: Ambassador OAuth API
  slug: getambassador-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getambassador-com/openapi/getambassador-com-oauth-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ambassador Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ambassador declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Ambassador
provider_slug: getambassador-com
scheme_count: 2
schemes:
- description: All API requests require a username and key to be defined, therefore you must have a company account with us before being able to successfully make requests. Endpoints take the form /{username}/{token}/json/...
  in: path
  name: path-credentials
  parameters:
  - username
  - token
  type: apiKey
- description: 'Exchange OAuth client credentials for a short-lived access token, then send it as an `Authorization: Bearer <token>` header on the `/{username}/{token}/json/...` endpoints. Replaces putting the username and API key in the URL path.'
  flow: clientCredentials
  name: oauth2-client-credentials
  request: 'JSON body: grant_type=client_credentials, client_id, client_secret'
  scopes: []
  tokenUrl: https://api.getambassador.com/api/v2/oauth/token
  type: oauth2
slug: getambassador-com-authentication
source_filename: getambassador-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource:\n- https://docs.getambassador.com/docs/overview\n- https://docs.getambassador.com/reference/oauth_token\n- https://docs.getambassador.com/reference/security\ndocs: https://docs.getambassador.com/reference/oauth_token\nnote: The saved OpenAPI declares no securitySchemes (credentials travel as the {username}/{token} path parameters), so this profile is read from the docs.\nschemes:\n- name: path-credentials\n  type: apiKey\n  in: path\n  parameters: [username, token]\n  description: All API requests require a username and key to be defined, therefore you must have a company account with us before being able to successfully make requests. Endpoints take the form /{username}/{token}/json/...\n- name: oauth2-client-credentials\n  type: oauth2\n  flow: clientCredentials\n  tokenUrl: https://api.getambassador.com/api/v2/oauth/token\n  description: 'Exchange OAuth client credentials for a short-lived access token, then send it as an\
  \ `Authorization: Bearer <token>` header on the `/{username}/{token}/json/...` endpoints. Replaces putting the username and API key in the URL path.'\n  request: 'JSON body: grant_type=client_credentials, client_id, client_secret'\n  scopes: []\nwebhook_signing:\n  header: X-MBSY-HMAC-SHA256\n  algorithm: HMAC-SHA256, base64-encoded, over the request body with the per-webhook secret token\n  docs: https://docs.getambassador.com/reference/security\ntransport: TLS 1.2 required (TLS 1.0 and 1.1 refused)\n"
source_yaml_url: https://artifacts.apis.io/getambassador-com/authentication/getambassador-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Referral Marketing
- Affiliate Marketing
- Customer Loyalty
- Marketing Automation
- Software-as-a-Service
---
