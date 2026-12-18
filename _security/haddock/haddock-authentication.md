---
anonymous_access: false
api_key_in: []
api_specs:
- filename: haddock-catalog-api-openapi.yml
  format: yaml
  label: haddock Catalog API
  slug: haddock-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haddock/openapi/haddock-catalog-api-openapi.yml
- filename: haddock-orders-api-openapi.yml
  format: yaml
  label: haddock Orders API
  slug: haddock-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haddock/openapi/haddock-orders-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: haddock Authentication
name_suffix: Authentication
oauth_flows: []
overview: haddock secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: haddock
provider_slug: haddock
scheme_count: 1
schemes:
- credential_provisioning: 'Per property: go to your property settings, scroll down to the Integrations section, connect the integration with the API, then retrieve the username, password and encoded token from the API integration settings.'
  description: The API uses Basic Authentication. The username and password are provided in the Authorization header as a Base64 encoded string (format username:password).
  example_header: 'Authorization: Basic eyJwcm9wZXJ0eUlEIjoiMTIzIiwidG9rZW4iOiJhYmMxMjMifQ=='
  failure_responses:
    '401': Unauthorized - missing or invalid token
    '403': Forbidden - integration not found or invalid token
  name: BasicAuth
  scheme: basic
  scope: per-property integration credential
  sources:
  - openapi/haddock-pos-api-openapi.yml
  type: http
slug: haddock-authentication
source_filename: haddock-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://pos-api.haddock.app/docs/yaml\ndocs: https://pos-api.haddock.app/docs\nsummary:\n  types:\n  - http\nschemes:\n- name: BasicAuth\n  type: http\n  scheme: basic\n  sources:\n  - openapi/haddock-pos-api-openapi.yml\n  description: >-\n    The API uses Basic Authentication. The username and password are provided in the Authorization\n    header as a Base64 encoded string (format username:password).\n  credential_provisioning: >-\n    Per property: go to your property settings, scroll down to the Integrations section, connect the\n    integration with the API, then retrieve the username, password and encoded token from the API\n    integration settings.\n  scope: per-property integration credential\n  example_header: 'Authorization: Basic eyJwcm9wZXJ0eUlEIjoiMTIzIiwidG9rZW4iOiJhYmMxMjMifQ=='\n  failure_responses:\n    '401': Unauthorized - missing or invalid token\n    '403': Forbidden - integration not found or invalid\
  \ token\noauth: none documented\nnote: The support article that also describes this integration (support.haddock.app/en/article/generic-integration-for-pos-systems-pm9g20/) now redirects to a login at web.haddock.app as of 2026-12-16 and could not be read.\n"
source_yaml_url: https://artifacts.apis.io/haddock/authentication/haddock-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Restaurants
- Hospitality
- Artificial Intelligence
- Restaurant Management
- Accounting
- Procurement
- Inventory
---
