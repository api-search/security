---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: anatomy-authentication-api-openapi.yml
  format: yaml
  label: Anatomy Authentication API
  slug: anatomy-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-authentication-api-openapi.yml
- filename: anatomy-bank-applications-api-openapi.yml
  format: yaml
  label: Anatomy Bank Applications API
  slug: anatomy-bank-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-bank-applications-api-openapi.yml
- filename: anatomy-businesses-api-openapi.yml
  format: yaml
  label: Anatomy Businesses API
  slug: anatomy-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-businesses-api-openapi.yml
- filename: anatomy-checks-api-openapi.yml
  format: yaml
  label: Anatomy Checks API
  slug: anatomy-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-checks-api-openapi.yml
- filename: anatomy-deposits-api-openapi.yml
  format: yaml
  label: Anatomy Deposits API
  slug: anatomy-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-deposits-api-openapi.yml
- filename: anatomy-document-sets-api-openapi.yml
  format: yaml
  label: Anatomy Document Sets API
  slug: anatomy-document-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-document-sets-api-openapi.yml
- filename: anatomy-documents-api-openapi.yml
  format: yaml
  label: Anatomy Documents API
  slug: anatomy-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-documents-api-openapi.yml
- filename: anatomy-patient-payments-api-openapi.yml
  format: yaml
  label: Anatomy Patient payments API
  slug: anatomy-patient-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-patient-payments-api-openapi.yml
- filename: anatomy-received-payments-api-openapi.yml
  format: yaml
  label: Anatomy Received payments API
  slug: anatomy-received-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-received-payments-api-openapi.yml
- filename: anatomy-remit-claims-api-openapi.yml
  format: yaml
  label: Anatomy Remit claims API
  slug: anatomy-remit-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-remit-claims-api-openapi.yml
- filename: anatomy-remits-api-openapi.yml
  format: yaml
  label: Anatomy Remits API
  slug: anatomy-remits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-remits-api-openapi.yml
- filename: anatomy-tasks-api-openapi.yml
  format: yaml
  label: Anatomy Tasks API
  slug: anatomy-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-tasks-api-openapi.yml
- filename: anatomy-users-api-openapi.yml
  format: yaml
  label: Anatomy Users API
  slug: anatomy-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-users-api-openapi.yml
- filename: anatomy-webhooks-api-openapi.yml
  format: yaml
  label: Anatomy Webhooks API
  slug: anatomy-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-webhooks-api-openapi.yml
auth_types:
- oauth2
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Anatomy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Anatomy secures its APIs with oauth2 and apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Anatomy
provider_slug: anatomy
scheme_count: 2
schemes:
- description: 'Create an API key (client_id + client_secret, secret shown once, expiration date set at creation) in the Anatomy app, then exchange it at POST /v1/oauth/token with grant_type client_credentials (JSON or form-encoded). Access tokens expire after 1 hour (expires_in: 3600).'
  flow: clientCredentials
  name: oauth2-client-credentials
  sources:
  - https://apidocs.anatomy.com/guides/authentication
  tokenUrl: https://api.anatomy.com/v1/oauth/token
  token_errors:
  - code: invalid_request
    status: 400
  - code: unsupported_grant_type
    status: 400
  - code: invalid_client
    status: 401
  type: oauth2
- description: 'M2M access token obtained via POST /v1/oauth/token, sent as "Authorization: Bearer <token>". The spec models it as an apiKey header, so generated clients take the whole header value including the Bearer prefix.'
  in: header
  name: bearer
  parameter: Authorization
  sources:
  - openapi/anatomy-openapi.yml
  - https://apidocs.anatomy.com/guides/openapi
  type: apiKey
slug: anatomy-authentication
source_filename: anatomy-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://apidocs.anatomy.com/guides/authentication\ndocs: https://apidocs.anatomy.com/guides/authentication\nsummary:\n  types:\n  - oauth2\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: oauth2-client-credentials\n  type: oauth2\n  flow: clientCredentials\n  tokenUrl: https://api.anatomy.com/v1/oauth/token\n  description: 'Create an API key (client_id + client_secret, secret shown once, expiration date set at creation)\n    in the Anatomy app, then exchange it at POST /v1/oauth/token with grant_type client_credentials (JSON or form-encoded).\n    Access tokens expire after 1 hour (expires_in: 3600).'\n  token_errors:\n  - status: 400\n    code: invalid_request\n  - status: 400\n    code: unsupported_grant_type\n  - status: 401\n    code: invalid_client\n  sources:\n  - https://apidocs.anatomy.com/guides/authentication\n- name: bearer\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'M2M access\
  \ token obtained via POST /v1/oauth/token, sent as \"Authorization: Bearer <token>\". The\n    spec models it as an apiKey header, so generated clients take the whole header value including the Bearer prefix.'\n  sources:\n  - openapi/anatomy-openapi.yml\n  - https://apidocs.anatomy.com/guides/openapi\nkey_management:\n  revoke: Revoke stops the key and every token minted from it; checked on every request.\n  rotate: Issues a new client secret; tokens minted before rotation keep working until they expire, up to one hour.\nscopes: scopes/anatomy-scopes.yml\n"
source_yaml_url: https://artifacts.apis.io/anatomy/authentication/anatomy-authentication.yml
summary_line: oauth2/apiKey · 2 schemes
tags:
- Company
- Healthcare
- Fintech
- Revenue Cycle Management
- Reconciliation
- Payments
- Medical Billing
---
