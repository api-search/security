---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: guardhat-com-areas-api-api-openapi.yml
  format: yaml
  label: Guardhat Areas API
  slug: guardhat-com-areas-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-areas-api-api-openapi.yml
- filename: guardhat-com-auth-api-api-openapi.yml
  format: yaml
  label: Guardhat Auth API
  slug: guardhat-com-auth-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-auth-api-api-openapi.yml
- filename: guardhat-com-forms-api-api-openapi.yml
  format: yaml
  label: Guardhat Forms API
  slug: guardhat-com-forms-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-forms-api-api-openapi.yml
- filename: guardhat-com-manufacturers-api-api-openapi.yml
  format: yaml
  label: Guardhat Manufacturers API
  slug: guardhat-com-manufacturers-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-manufacturers-api-api-openapi.yml
- filename: guardhat-com-orgs-api-api-openapi.yml
  format: yaml
  label: Guardhat Orgs API
  slug: guardhat-com-orgs-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-orgs-api-api-openapi.yml
- filename: guardhat-com-permissions-api-api-openapi.yml
  format: yaml
  label: Guardhat Permissions API
  slug: guardhat-com-permissions-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-permissions-api-api-openapi.yml
- filename: guardhat-com-product-models-api-api-openapi.yml
  format: yaml
  label: Guardhat Product Models API
  slug: guardhat-com-product-models-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-product-models-api-api-openapi.yml
- filename: guardhat-com-products-api-api-openapi.yml
  format: yaml
  label: Guardhat Products API
  slug: guardhat-com-products-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-products-api-api-openapi.yml
- filename: guardhat-com-roles-api-api-openapi.yml
  format: yaml
  label: Guardhat Roles API
  slug: guardhat-com-roles-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-roles-api-api-openapi.yml
- filename: guardhat-com-taxonomies-api-api-openapi.yml
  format: yaml
  label: Guardhat Taxonomies API
  slug: guardhat-com-taxonomies-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-taxonomies-api-api-openapi.yml
- filename: guardhat-com-users-api-api-openapi.yml
  format: yaml
  label: Guardhat Users API
  slug: guardhat-com-users-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-users-api-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Guardhat Authentication
name_suffix: Authentication
oauth_flows: []
overview: Guardhat secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Guardhat
provider_slug: guardhat-com
scheme_count: 1
schemes:
- description: The only securityScheme in the published Aatmunn-IO REST API definition. Despite the name "iiop_oauth" it is declared as type apiKey carried in the Authorization header, not as an OAuth2 scheme, and every operation (including the auth operations) lists it under security.
  in: header
  name: iiop_oauth
  parameter: Authorization
  sources:
  - openapi/guardhat-com-aatmunn-io-rest-api-openapi.yml
  type: apiKey
slug: guardhat-com-authentication
source_filename: guardhat-com-authentication.yml
source_heading: Authentication Profile
source_url: openapi/guardhat-com-aatmunn-io-rest-api-openapi.yml
source_yaml: "generated: '2026-12-17'\nmethod: searched\nsource: https://docs.aatmunn.com/reference/authenticateuserusingpost.md\ndocs: https://docs.aatmunn.com/reference/authenticateuserusingpost\nsources:\n- openapi/guardhat-com-aatmunn-io-rest-api-openapi.yml\n- https://docs.aatmunn.com/reference/authenticateuserusingpost.md\n- https://docs.aatmunn.com/llms.txt\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: iiop_oauth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: The only securityScheme in the published Aatmunn-IO REST API definition. Despite the\n    name \"iiop_oauth\" it is declared as type apiKey carried in the Authorization header, not as an\n    OAuth2 scheme, and every operation (including the auth operations) lists it under security.\n  sources:\n  - openapi/guardhat-com-aatmunn-io-rest-api-openapi.yml\ntoken_flows:\n- name: User login\n  operationId: authenticateUserUsingPOST\n  path: POST /io/api/v3/auth/login\n  request_fields:\
  \ [clientId, clientSecret, password, userName]\n  docs: https://docs.aatmunn.com/reference/authenticateuserusingpost\n- name: Refresh token\n  operationId: getRefreshTokenUsingPOST\n  path: POST /io/api/v3/auth/refresh-token\n  summary: Generates a new authentication token using a refresh token\n  request_fields: [clientId, clientSecret, refreshToken]\n- name: SSO access token\n  operationId: getAuthorizationAccessTokenUsingPOST\n  path: POST /io/api/v3/auth/sso-access-token\n  summary: This will return the Access Token after SSO Login\n  request_fields: [clientId, clientSecret, code, sessionState]\n- name: Identity provider URI\n  operationId: getIdentityProviderURIUsingPOST\n  path: POST /io/api/v3/auth/idp-uri\n  summary: This will return the Identity Provider's URI\nnote: The docs are a ReadMe API reference only, with no prose authentication guide. They do not state\n  the token format, the Authorization header prefix (e.g. Bearer), token lifetime, or how clientId /\n  clientSecret\
  \ are issued. Read from the docs only; no auth endpoint was called.\n"
source_yaml_url: https://artifacts.apis.io/guardhat-com/authentication/guardhat-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Industrial Safety
- Worker Safety
- Connected Worker
- Wearables
- Asset Tracking
- Gas Detection
- Industrial IoT
---
