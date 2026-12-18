---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: heycharge-auth-api-openapi.yml
  format: yaml
  label: HeyCharge Auth API
  slug: heycharge-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heycharge/openapi/heycharge-auth-api-openapi.yml
- filename: heycharge-chargers-api-openapi.yml
  format: yaml
  label: HeyCharge Chargers API
  slug: heycharge-chargers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heycharge/openapi/heycharge-chargers-api-openapi.yml
- filename: heycharge-properties-api-openapi.yml
  format: yaml
  label: HeyCharge Properties API
  slug: heycharge-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heycharge/openapi/heycharge-properties-api-openapi.yml
- filename: heycharge-sessions-api-openapi.yml
  format: yaml
  label: HeyCharge Sessions API
  slug: heycharge-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heycharge/openapi/heycharge-sessions-api-openapi.yml
- filename: heycharge-sites-api-openapi.yml
  format: yaml
  label: HeyCharge Sites API
  slug: heycharge-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heycharge/openapi/heycharge-sites-api-openapi.yml
- filename: heycharge-users-api-openapi.yml
  format: yaml
  label: HeyCharge Users API
  slug: heycharge-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heycharge/openapi/heycharge-users-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: HeyCharge Authentication
name_suffix: Authentication
oauth_flows: []
overview: HeyCharge secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: HeyCharge
provider_slug: heycharge
scheme_count: 2
schemes:
- description: 'From the published spec: "All endpoints (except `/auth/*`) require a Bearer token obtained from `POST /auth/sign-in`. The token expires in 3 hours." The token is a JWT that carries the caller''s B2B; signIn takes email/password credentials (UserCredentials schema).'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/heycharge-b2b-openapi.yml
  token_endpoint: POST /auth/sign-in (operationId signIn)
  token_lifetime: 3 hours
  type: http
- in: header
  name: ApiKeyAuth
  parameter: x-heycharge-api-key
  sources:
  - openapi/heycharge-b2b-openapi.yml
  type: apiKey
slug: heycharge-authentication
source_filename: heycharge-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.heycharge.com/b2b/openapi.yaml\ndocs: https://docs.heycharge.com/b2b\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'From the published spec: \"All endpoints (except `/auth/*`) require a Bearer token obtained from `POST /auth/sign-in`. The token expires in 3 hours.\" The token is a JWT that carries the caller''s B2B; signIn takes email/password credentials (UserCredentials schema).'\n  token_endpoint: POST /auth/sign-in (operationId signIn)\n  token_lifetime: 3 hours\n  sources:\n  - openapi/heycharge-b2b-openapi.yml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-heycharge-api-key\n  sources:\n  - openapi/heycharge-b2b-openapi.yml\nauthorization:\n  model: role-based\n  description: 'Roles are assigned by HeyCharge during onboarding. Write endpoints (POST/PATCH/DELETE) require one of ResellerAdmin,\
  \ DomainManager, SiteManager or Installer. TenantGroupAdmin and B2bMemberGroupMember are read-only.'\n  roles: [ResellerAdmin, DomainManager, SiteManager, Installer, TenantGroupAdmin, B2bMemberGroupMember]\n  tenant_override: 'Users with the BackofficeAdmin flag may send a `b2bid` header to act for any B2B. For everyone else the B2B in the JWT is enforced.'\nself_service_credentials: false\nnotes: 'The marketing page https://www.heycharge.com/products/sdk/ lists \"Authentication OAuth 2.0\", and its code sample uses an apiKey of the form ''hc_live_...''. The published B2B contract declares no oauth2 scheme and documents no key prefix. Only what the contract documents is recorded as a scheme here. We did not call the auth endpoints.'\n"
source_yaml_url: https://artifacts.apis.io/heycharge/authentication/heycharge-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- EV Charging
- Electric Vehicles
- Charge Point Management
- Bluetooth
- OCPP
- Energy
- SDK
---
