---
anonymous_access: false
api_key_in: []
api_specs:
- filename: getlabs-appointment-api-openapi.yml
  format: yaml
  label: Getlabs Appointment API
  slug: getlabs-appointment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-appointment-api-openapi.yml
- filename: getlabs-appointment-group-api-openapi.yml
  format: yaml
  label: Getlabs Appointment Group API
  slug: getlabs-appointment-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-appointment-group-api-openapi.yml
- filename: getlabs-appointment-requests-api-openapi.yml
  format: yaml
  label: Getlabs Appointment Requests API
  slug: getlabs-appointment-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-appointment-requests-api-openapi.yml
- filename: getlabs-availability-api-openapi.yml
  format: yaml
  label: Getlabs Availability API
  slug: getlabs-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-availability-api-openapi.yml
- filename: getlabs-cancellation-reasons-api-openapi.yml
  format: yaml
  label: Getlabs Cancellation Reasons API
  slug: getlabs-cancellation-reasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-cancellation-reasons-api-openapi.yml
- filename: getlabs-file-api-openapi.yml
  format: yaml
  label: Getlabs File API
  slug: getlabs-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-file-api-openapi.yml
- filename: getlabs-investigation-api-openapi.yml
  format: yaml
  label: Getlabs Investigation API
  slug: getlabs-investigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-investigation-api-openapi.yml
- filename: getlabs-lab-order-details-api-openapi.yml
  format: yaml
  label: Getlabs Lab Order Details API
  slug: getlabs-lab-order-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-lab-order-details-api-openapi.yml
- filename: getlabs-oauth-api-openapi.yml
  format: yaml
  label: Getlabs OAuth API
  slug: getlabs-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-oauth-api-openapi.yml
- filename: getlabs-patient-api-openapi.yml
  format: yaml
  label: Getlabs Patient API
  slug: getlabs-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-patient-api-openapi.yml
- filename: getlabs-payment-api-openapi.yml
  format: yaml
  label: Getlabs Payment API
  slug: getlabs-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-payment-api-openapi.yml
- filename: getlabs-product-api-openapi.yml
  format: yaml
  label: Getlabs Product API
  slug: getlabs-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-product-api-openapi.yml
- filename: getlabs-service-area-api-openapi.yml
  format: yaml
  label: Getlabs Service Area API
  slug: getlabs-service-area-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-service-area-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Getlabs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Getlabs secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Getlabs
provider_slug: getlabs
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Used on /oauth/token endpoint to request an access_token
  name: jwt-bearer-flow
  scheme: bearer
  sources:
  - openapi/getlabs-openapi.yml
  type: http
slug: getlabs-authentication
source_filename: getlabs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/getlabs-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: jwt-bearer-flow\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Used on /oauth/token endpoint to request an access_token\n  sources:\n  - openapi/getlabs-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/getlabs/authentication/getlabs-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Healthcare
- Diagnostics
- At-Home Services
---
