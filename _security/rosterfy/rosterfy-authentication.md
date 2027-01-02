---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rosterfy-account-module-api-openapi.yml
  format: yaml
  label: Rosterfy Account Module API
  slug: rosterfy-account-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-account-module-api-openapi.yml
- filename: rosterfy-authentication-api-openapi.yml
  format: yaml
  label: Rosterfy Authentication API
  slug: rosterfy-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-authentication-api-openapi.yml
- filename: rosterfy-automatic-rostering-api-openapi.yml
  format: yaml
  label: Rosterfy Automatic Rostering API
  slug: rosterfy-automatic-rostering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-automatic-rostering-api-openapi.yml
- filename: rosterfy-blog-module-api-openapi.yml
  format: yaml
  label: Rosterfy Blog Module API
  slug: rosterfy-blog-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-blog-module-api-openapi.yml
- filename: rosterfy-certificate-module-api-openapi.yml
  format: yaml
  label: Rosterfy Certificate Module API
  slug: rosterfy-certificate-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-certificate-module-api-openapi.yml
- filename: rosterfy-event-module-api-openapi.yml
  format: yaml
  label: Rosterfy Event Module API
  slug: rosterfy-event-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-event-module-api-openapi.yml
- filename: rosterfy-form-module-api-openapi.yml
  format: yaml
  label: Rosterfy Form Module API
  slug: rosterfy-form-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-form-module-api-openapi.yml
- filename: rosterfy-headcount-module-api-openapi.yml
  format: yaml
  label: Rosterfy Headcount Module API
  slug: rosterfy-headcount-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-headcount-module-api-openapi.yml
- filename: rosterfy-inventory-module-api-openapi.yml
  format: yaml
  label: Rosterfy Inventory Module API
  slug: rosterfy-inventory-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-inventory-module-api-openapi.yml
- filename: rosterfy-me-module-api-openapi.yml
  format: yaml
  label: Rosterfy Me Module API
  slug: rosterfy-me-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-me-module-api-openapi.yml
- filename: rosterfy-report-module-api-openapi.yml
  format: yaml
  label: Rosterfy Report Module API
  slug: rosterfy-report-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-report-module-api-openapi.yml
- filename: rosterfy-reward-point-api-openapi.yml
  format: yaml
  label: Rosterfy Reward Point API
  slug: rosterfy-reward-point-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-reward-point-api-openapi.yml
- filename: rosterfy-role-offer-module-api-openapi.yml
  format: yaml
  label: Rosterfy Role Offer Module API
  slug: rosterfy-role-offer-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-role-offer-module-api-openapi.yml
- filename: rosterfy-shift-module-api-openapi.yml
  format: yaml
  label: Rosterfy Shift Module API
  slug: rosterfy-shift-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-shift-module-api-openapi.yml
- filename: rosterfy-training-module-api-openapi.yml
  format: yaml
  label: Rosterfy Training Module API
  slug: rosterfy-training-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-training-module-api-openapi.yml
- filename: rosterfy-user-module-api-openapi.yml
  format: yaml
  label: Rosterfy User Module API
  slug: rosterfy-user-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-user-module-api-openapi.yml
- filename: rosterfy-utilities-api-openapi.yml
  format: yaml
  label: Rosterfy Utilities API
  slug: rosterfy-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-utilities-api-openapi.yml
auth_types: []
description: OAuth2 password (and refresh token) flow
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rosterfy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rosterfy declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Rosterfy
provider_slug: rosterfy
scheme_count: 1
schemes:
- evidence: 'Every other endpoint in this API expects the result in an Authorization: Bearer <access_token> header, so this is the first call an integration makes.'
  flows:
  - client_credentials
  - password
  - refresh_token
  how_to_obtain: Create a personal access client via the /api/v2/oauth/clients endpoint to get a client_id; the client_secret is issued by Rosterfy and not returned by any endpoint.
  name: OAuth2 Password
  token_url: /api/v2/oauth/token
  type: oauth2
slug: rosterfy-authentication
source_filename: rosterfy-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.rosterfy.com/api-docs/openapi/authentication
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.rosterfy.com/api-docs/openapi/authentication\nsources:\n- https://developer.rosterfy.com/api-docs/openapi/authentication\ndescription: OAuth2 password (and refresh token) flow\nschemes:\n- type: oauth2\n  name: OAuth2 Password\n  evidence: 'Every other endpoint in this API expects the result in an Authorization: Bearer <access_token> header, so this is the first call\n    an integration makes.'\n  flows:\n  - client_credentials\n  - password\n  - refresh_token\n  token_url: /api/v2/oauth/token\n  how_to_obtain: Create a personal access client via the /api/v2/oauth/clients endpoint to get a client_id; the client_secret is issued by Rosterfy\n    and not returned by any endpoint.\nnote: Credentials are sent in the request body as JSON or application/x-www-form-urlencoded.\ndocs: https://developer.rosterfy.com/api-docs/openapi/authentication\n"
source_yaml_url: https://artifacts.apis.io/rosterfy/authentication/rosterfy-authentication.yml
summary_line: 1 scheme
tags:
- Volunteer Management
- Non-Profit
- Cities
- Event
- Scheduling
- Artificial Intelligence
- Compliance
---
