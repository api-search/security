---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cyberqp-account-api-openapi.yml
  format: yaml
  label: CyberQP Account API
  slug: cyberqp-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-account-api-openapi.yml
- filename: cyberqp-auth-api-openapi.yml
  format: yaml
  label: CyberQP Auth API
  slug: cyberqp-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-auth-api-openapi.yml
- filename: cyberqp-customer-api-openapi.yml
  format: yaml
  label: CyberQP Customer API
  slug: cyberqp-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-customer-api-openapi.yml
- filename: cyberqp-events-api-openapi.yml
  format: yaml
  label: CyberQP Events API
  slug: cyberqp-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-events-api-openapi.yml
- filename: cyberqp-identityverification-api-openapi.yml
  format: yaml
  label: CyberQP Identity Verification API
  slug: cyberqp-identityverification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-identityverification-api-openapi.yml
- filename: cyberqp-jit-api-openapi.yml
  format: yaml
  label: CyberQP Jit API
  slug: cyberqp-jit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-jit-api-openapi.yml
- filename: cyberqp-jit-policies-api-openapi.yml
  format: yaml
  label: CyberQP Jit Policies API
  slug: cyberqp-jit-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-jit-policies-api-openapi.yml
- filename: cyberqp-tenant-api-openapi.yml
  format: yaml
  label: CyberQP Tenant API
  slug: cyberqp-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-tenant-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: CyberQP Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: CyberQP secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: CyberQP
provider_slug: cyberqp
scheme_count: 1
schemes:
- bearer: true
  flows:
  - authorizationUrl: https://ca.cyberqp.com/oauth2/auth
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://ca.cyberqp.com/oauth2/token
  name: oauth2
  sources:
  - openapi/cyberqp-openapi.yml
  type: oauth2
slug: cyberqp-authentication
source_filename: cyberqp-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://tours.cyberqp.com/answers/cyberqp-public-api-documentation\ndocs: https://tours.cyberqp.com/answers/cyberqp-public-api-documentation\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  bearer: true\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://ca.cyberqp.com/oauth2/auth\n    tokenUrl: https://ca.cyberqp.com/oauth2/token\n    scopes: 4\n  sources:\n  - openapi/cyberqp-openapi.yml\ntoken_acquisition:\n  interactive: true\n  non_interactive: false\n  docs_text: \"Consuming this endpoint from swagger has no effect. To generate and access an accessToken and refreshToken, add the path /api/v1/auth/login in your browser and you will be prompted to login from the CyberQP Dashboard.\"\n  refresh: POST /api/v1/auth/refresh-token (AuthController_refreshToken_v1) - \"Refresh an OAuth2 token using a refresh token\"\n  revoke: POST /api/v1/auth/revoke-token\
  \ (AuthController_revokeToken_v1) - \"Revoke all tokens for a specific technician by ID\"\nnote: Tokens are issued to a technician who logs in through the CyberQP Dashboard in a browser; the docs publish no client-credentials or API-key flow. The help-center \"CyberQP API\" collection (help.cyberqp.com/collections/9811106405-integrations-cyberqp-api) renders no public articles (login required). Auth endpoints were read from the docs, never called.\n"
source_yaml_url: https://artifacts.apis.io/cyberqp/authentication/cyberqp-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Cybersecurity
- Privileged Access Management
- Identity And Access Management
- Managed Service Providers
- Just-In-Time Access
- Password Management
---
