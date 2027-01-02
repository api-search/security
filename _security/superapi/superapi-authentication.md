---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SuperAPI Authentication
name_suffix: Authentication
oauth_flows: []
overview: SuperAPI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SuperAPI
provider_slug: superapi
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: JWT (JSON Web Token) Authentication - This method allows you to secure your APIs using industry-standard JSON Web Tokens, providing a stateless, secure way to authenticate requests.
  example_header: 'Authorization: Bearer $YOUR_JWT_TOKEN'
  example_source: https://trysuperapi.com/docs/testing-superapi
  header: Authorization
  identity_claims:
    configured_by: JSON path into the JWT payload (e.g. $.id or $.data.identifier)
    purpose: Identity-based cache isolation across users, tenants or authorization rules
  in: header
  name: jwt
  scheme: bearer
  type: http
- description: Unauthenticated Access - This option permits public access to selected endpoints without requiring authentication tokens.
  name: unauthenticated
  type: none
slug: superapi-authentication
source_filename: superapi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://trysuperapi.com/docs/authentication\ndocs: https://trysuperapi.com/docs/authentication\nsummary: SuperAPI is a caching gateway placed in front of a customer's own API. The gateway supports JWT (JSON Web Token) authentication or unauthenticated access per endpoint; when JWT is configured, callers send the same Authorization header their origin API expects, and SuperAPI can extract values from the JWT payload (configured by JSON path) to isolate cache entries per user or tenant. Gateway configuration itself is done in the SuperAPI dashboard (trysuperapi.com/app); no management API or API-key scheme is documented.\nschemes:\n- name: jwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  in: header\n  header: Authorization\n  description: 'JWT (JSON Web Token) Authentication - This method allows you to secure your APIs using industry-standard JSON Web Tokens, providing a stateless, secure way to authenticate requests.'\n\
  \  example_header: 'Authorization: Bearer $YOUR_JWT_TOKEN'\n  example_source: https://trysuperapi.com/docs/testing-superapi\n  identity_claims:\n    configured_by: JSON path into the JWT payload (e.g. $.id or $.data.identifier)\n    purpose: Identity-based cache isolation across users, tenants or authorization rules\n- name: unauthenticated\n  type: none\n  description: 'Unauthenticated Access - This option permits public access to selected endpoints without requiring authentication tokens.'\n"
source_yaml_url: https://artifacts.apis.io/superapi/authentication/superapi-authentication.yml
summary_line: 2 schemes
tags:
- Company
- API Gateway
- Caching
- Change Data Capture
- Performance
- Developer Tools
- Y Combinator
---
