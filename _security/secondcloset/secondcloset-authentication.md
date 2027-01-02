---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: secondcloset-labels-api-openapi.yml
  format: yaml
  label: Second Closet Labels API
  slug: secondcloset-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondcloset/openapi/secondcloset-labels-api-openapi.yml
- filename: secondcloset-orders-api-openapi.yml
  format: yaml
  label: Second Closet Orders API
  slug: secondcloset-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondcloset/openapi/secondcloset-orders-api-openapi.yml
- filename: secondcloset-rates-api-openapi.yml
  format: yaml
  label: Second Closet Rates API
  slug: secondcloset-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondcloset/openapi/secondcloset-rates-api-openapi.yml
- filename: secondcloset-service-accounts-tokens-api-openapi.yml
  format: yaml
  label: Second Closet Service Accounts & Tokens API
  slug: secondcloset-service-accounts-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondcloset/openapi/secondcloset-service-accounts-tokens-api-openapi.yml
- filename: secondcloset-tracking-api-openapi.yml
  format: yaml
  label: Second Closet Tracking API
  slug: secondcloset-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondcloset/openapi/secondcloset-tracking-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Second Closet Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Second Closet secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Second Closet
provider_slug: secondcloset
scheme_count: 2
schemes:
- description: "The GoBolt Parcel APIs use the [OAuth 2.0 protocol](https://www.oauth.com/oauth2-servers/access-tokens/) for authentication and authorization. GoBolt supports the [client credentials](https://www.oauth.com/oauth2-servers/access-tokens/) grant type for Oauth 2.0 \n\nBefore authenticating with the APIs listed in this document, you must have a GoBolt Parcel `user account` created with your email and pa"
  flows:
  - flow: clientCredentials
    scopes: 0
    tokenUrl: /oauth/token
  name: OAuth2
  sources:
  - openapi/secondcloset-parcel-openapi.yml
  type: oauth2
- description: Once you've generated a `token` with the first step of the OAuth 2.0 flow, you must include a `Authorization` header with the token to make authenticated requests to secure endpoints.
  in: header
  name: Authorization-Header
  parameter: Authorization
  sources:
  - openapi/secondcloset-parcel-openapi.yml
  type: apiKey
slug: secondcloset-authentication
source_filename: secondcloset-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.docs.parcel.gobolt.com/swagger.yml\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: /oauth/token\n    scopes: 0\n  description: \"The GoBolt Parcel APIs use the [OAuth 2.0 protocol](https://www.oauth.com/oauth2-servers/access-tokens/)\\\n    \\ for authentication and authorization. GoBolt supports the [client credentials](https://www.oauth.com/oauth2-servers/access-tokens/)\\\n    \\ grant type for Oauth 2.0 \\n\\nBefore authenticating with the APIs listed in this document, you must have a\\\n    \\ GoBolt Parcel `user account` created with your email and pa\"\n  sources:\n  - openapi/secondcloset-parcel-openapi.yml\n- name: Authorization-Header\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: Once you've generated a `token` with the\
  \ first step of the OAuth 2.0 flow, you must include a `Authorization`\n    header with the token to make authenticated requests to secure endpoints.\n  sources:\n  - openapi/secondcloset-parcel-openapi.yml\ndocs: https://www.docs.parcel.gobolt.com/\nflow_notes:\n  service_user: A GoBolt Parcel user account (email & password) is exchanged for service-account credentials via\n    POST /users/service or the GoBolt Parcel Portal (https://www.parcel-stage.gobolt.com/serviceUser).\n  token: POST /oauth/token exchanges the service account client_id (username) and client_secret (password) for an\n    access_token; grant_type must be client_credentials.\n  token_lifetime_seconds: 3600\n  token_lifetime_text: GoBolt Parcel API's access tokens are valid for 3600 seconds.\n  refresh: A refresh_token is issued and can be sent to /oauth/token to obtain a new access token.\n  header: The access token is sent in the HTTP Authorization request header on every subsequent request.\nnon_interactive: true\n"
source_yaml_url: https://artifacts.apis.io/secondcloset/authentication/secondcloset-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- Self Storage
- Logistics
- Fulfillment
- Last Mile Delivery
- Canada
---
