---
anonymous_access: false
api_key_in: []
api_specs:
- filename: accountchek-com-openapi-generated.yml
  format: yaml
  label: AccountChek Verifier API
  slug: verifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountchek-com/openapi/_ae-authored/accountchek-com-openapi-generated.yml
- filename: accountchek-com-openapi-generated.yml
  format: yaml
  label: AccountChek Validator API
  slug: validator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountchek-com/openapi/_ae-authored/accountchek-com-openapi-generated.yml
- filename: accountchek-com-openapi-generated.yml
  format: yaml
  label: AccountChek Verifier REST API v1
  slug: verifier-api-v1
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountchek-com/openapi/_ae-authored/accountchek-com-openapi-generated.yml
auth_types:
- http
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: AccountChek Authentication
name_suffix: Authentication
oauth_flows: []
overview: AccountChek secures its APIs with http and apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AccountChek
provider_slug: accountchek-com
scheme_count: 3
schemes:
- applies_to: AccountChek Verifier API (https://api.accountchek.com/v2, https://verifierapi.accountchek.com/v1)
  description: The API supports accepting user credentials through the HTTP Authorization header using the Basic authentication scheme. A Client-Id header is noted for users whose single email is linked to multiple client ids.
  docs: https://docs.accountchek.com/v2/api/verifier
  name: basicAuth
  roles_docs: https://docs.accountchek.com/howto/provisioning_verifiers
  scheme: basic
  type: http
- applies_to: AccountChek Validator API (https://validatorapi.accountchek.com)
  description: Authorization for the calls to the API is via Id and Key, assigned when you have been authorized to make calls to the API.
  docs: https://docs.accountchek.com/v2/api/validator
  format: token <Id>:<Key>
  header: Authorization
  in: header
  name: validatorToken
  type: apiKey
- applies_to: Integration partner platforms (POS/LOS), every call, CTE and production
  description: Static GUID identifying the integration platform; not a credential on its own.
  docs: https://docs.accountchek.com/v2/howto/integratorid
  header: X-AccountChek-Integrator-Id
  in: header
  name: integratorId
  type: apiKey
slug: accountchek-com-authentication
source_filename: accountchek-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://docs.accountchek.com/v2/api/verifier\ndocs: https://docs.accountchek.com/v2/api/verifier\nsummary: The Verifier API (v1 and v2) uses HTTP Basic authentication with an individual verifier user's credentials,\n  set up at the company level with an assigned role; the Validator API uses an Id and Key issued by AccountChek in\n  an Authorization token header. Integration platforms additionally identify themselves with a static IntegratorId\n  header.\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  applies_to: AccountChek Verifier API (https://api.accountchek.com/v2, https://verifierapi.accountchek.com/v1)\n  description: The API supports accepting user credentials through the HTTP Authorization header using the Basic\n    authentication scheme. A Client-Id header is noted for users whose single email is linked to multiple client ids.\n  docs: https://docs.accountchek.com/v2/api/verifier\n  roles_docs: https://docs.accountchek.com/howto/provisioning_verifiers\n\
  - name: validatorToken\n  type: apiKey\n  in: header\n  header: Authorization\n  format: token <Id>:<Key>\n  applies_to: AccountChek Validator API (https://validatorapi.accountchek.com)\n  description: Authorization for the calls to the API is via Id and Key, assigned when you have been authorized to\n    make calls to the API.\n  docs: https://docs.accountchek.com/v2/api/validator\n- name: integratorId\n  type: apiKey\n  in: header\n  header: X-AccountChek-Integrator-Id\n  applies_to: Integration partner platforms (POS/LOS), every call, CTE and production\n  description: Static GUID identifying the integration platform; not a credential on its own.\n  docs: https://docs.accountchek.com/v2/howto/integratorid\n"
source_yaml_url: https://artifacts.apis.io/accountchek-com/authentication/accountchek-com-authentication.yml
summary_line: http/apiKey · header Authorization, X-AccountChek-Integrator-Id · 3 schemes
tags:
- Company
- Mortgage
- Verification of Assets
- Income Verification
- Employment Verification
- Lending
- Financial Services
---
