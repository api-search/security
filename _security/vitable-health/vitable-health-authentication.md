---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vitable-health-auth-api-openapi.yml
  format: yaml
  label: Vitable Health Auth API
  slug: vitable-health-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-auth-api-openapi.yml
- filename: vitable-health-carrierapplications-api-openapi.yml
  format: yaml
  label: Vitable Health Carrier Applications API
  slug: vitable-health-carrierapplications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-carrierapplications-api-openapi.yml
- filename: vitable-health-employees-api-openapi.yml
  format: yaml
  label: Vitable Health Employees API
  slug: vitable-health-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-employees-api-openapi.yml
- filename: vitable-health-employers-api-openapi.yml
  format: yaml
  label: Vitable Health Employers API
  slug: vitable-health-employers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-employers-api-openapi.yml
- filename: vitable-health-enrollments-api-openapi.yml
  format: yaml
  label: Vitable Health Enrollments API
  slug: vitable-health-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-enrollments-api-openapi.yml
- filename: vitable-health-groups-api-openapi.yml
  format: yaml
  label: Vitable Health Groups API
  slug: vitable-health-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-groups-api-openapi.yml
- filename: vitable-health-healthwallets-api-openapi.yml
  format: yaml
  label: Vitable Health Health Wallets API
  slug: vitable-health-healthwallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-healthwallets-api-openapi.yml
- filename: vitable-health-members-api-openapi.yml
  format: yaml
  label: Vitable Health Members API
  slug: vitable-health-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-members-api-openapi.yml
- filename: vitable-health-organizationdomains-api-openapi.yml
  format: yaml
  label: Vitable Health Organization Domains API
  slug: vitable-health-organizationdomains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-organizationdomains-api-openapi.yml
- filename: vitable-health-organizations-api-openapi.yml
  format: yaml
  label: Vitable Health Organizations API
  slug: vitable-health-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-organizations-api-openapi.yml
- filename: vitable-health-organizationuserinvitations-api-openapi.yml
  format: yaml
  label: Vitable Health Organization User Invitations API
  slug: vitable-health-organizationuserinvitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-organizationuserinvitations-api-openapi.yml
- filename: vitable-health-plans-api-openapi.yml
  format: yaml
  label: Vitable Health Plans API
  slug: vitable-health-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-plans-api-openapi.yml
- filename: vitable-health-sync-api-openapi.yml
  format: yaml
  label: Vitable Health Sync API
  slug: vitable-health-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-sync-api-openapi.yml
- filename: vitable-health-webhookevents-api-openapi.yml
  format: yaml
  label: Vitable Health Webhook Events API
  slug: vitable-health-webhookevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-webhookevents-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Vitable Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vitable Health declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Vitable Health
provider_slug: vitable-health
scheme_count: 2
schemes:
- evidence: 'Send the API key as a Bearer token in the `Authorization` header:'
  header: Authorization
  how_to_obtain: Contact the Vitable team (mailto:dev@vitablehealth.com) to request credentials.
  key_prefix: vit_apk_
  location: header
  name: API Key
  openapi_scheme: APIKeyAuth
  type: http-bearer
- evidence: A Drop must never receive your API key. Instead, your backend calls POST /v1/auth/access-tokens and returns the short-lived result to your frontend.
  header: Authorization
  issued_by: POST /v1/auth/access-tokens (auth_issue_access_token), grant_type client_credentials with a bound_entity of type employee or employer
  key_prefix: vit_at_
  lifetime: short-lived; response carries expires_in (example 910) and the docs say not to assume a fixed lifetime
  location: header
  name: Bound access token
  type: http-bearer
  use: Vitable Drops widgets in the browser; scoped to one employee or employer
slug: vitable-health-authentication
source_filename: vitable-health-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.vitablehealth.com/getting-started/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.vitablehealth.com/getting-started/authentication.md\nsources:\n- https://developer.vitablehealth.com/getting-started/authentication.md\n- https://developer.vitablehealth.com/api/auth/issue-access-token.md\n- https://developer.vitablehealth.com/api/auth/issue-access-token\n- https://developer.vitablehealth.com/getting-started/sdk-migration.md\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Send the API key as a Bearer token in the `Authorization` header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Contact the Vitable team (mailto:dev@vitablehealth.com) to request credentials.\n  key_prefix: vit_apk_\n  openapi_scheme: APIKeyAuth\n- type: http-bearer\n  name: Bound access token\n  key_prefix: vit_at_\n  location: header\n  header: Authorization\n  issued_by: POST /v1/auth/access-tokens (auth_issue_access_token),\
  \ grant_type client_credentials with a bound_entity of type employee or employer\n  lifetime: short-lived; response carries expires_in (example 910) and the docs say not to assume a fixed lifetime\n  use: Vitable Drops widgets in the browser; scoped to one employee or employer\n  evidence: A Drop must never receive your API key. Instead, your backend calls POST /v1/auth/access-tokens and returns the short-lived result to your frontend.\ndocs: https://developer.vitablehealth.com/getting-started/authentication.md\nsdk_env_var: VITABLE_CONNECT_API_KEY\nnote: Some operations (e.g. employees_reactivate_employee) state that they require an API key and do not accept access tokens.\n"
source_yaml_url: https://artifacts.apis.io/vitable-health/authentication/vitable-health-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Health Benefits
- Healthcare
- Embedded Benefits
- ICHRA
- Payroll
- Human Resources
- Insurance
- Webhook
---
