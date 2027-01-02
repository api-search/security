---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: odie-pet-insurance-breed-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Breed API
  slug: odie-pet-insurance-breed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-breed-api-openapi.yml
- filename: odie-pet-insurance-cart-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Cart API
  slug: odie-pet-insurance-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-cart-api-openapi.yml
- filename: odie-pet-insurance-claim-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Claim API
  slug: odie-pet-insurance-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-claim-api-openapi.yml
- filename: odie-pet-insurance-document-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Document API
  slug: odie-pet-insurance-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-document-api-openapi.yml
- filename: odie-pet-insurance-pet-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Pet API
  slug: odie-pet-insurance-pet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-pet-api-openapi.yml
- filename: odie-pet-insurance-policy-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Policy API
  slug: odie-pet-insurance-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-policy-api-openapi.yml
- filename: odie-pet-insurance-quote-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Quote API
  slug: odie-pet-insurance-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-quote-api-openapi.yml
- filename: odie-pet-insurance-renewals-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Renewals API
  slug: odie-pet-insurance-renewals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-renewals-api-openapi.yml
- filename: odie-pet-insurance-user-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance User API
  slug: odie-pet-insurance-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-user-api-openapi.yml
- filename: odie-pet-insurance-webhook-events-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Webhook Events API
  slug: odie-pet-insurance-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-webhook-events-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Odie Pet Insurance Authentication
name_suffix: Authentication
oauth_flows: []
overview: Odie Pet Insurance secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Odie Pet Insurance
provider_slug: odie-pet-insurance
scheme_count: 1
schemes:
- description: You will need an API key to use this API, please contact your Odie contact for this. You will be issued with an API key for SANDBOX access at first, all quotes, policies, etc created with this key will be in sandbox mode. Once you are ready to launch, we will issue you with another API key for LIVE mode.
  in: header
  name: X-API-KEY
  parameter: X-API-KEY
  sources:
  - openapi/odie-pet-insurance-insurance-service-api-openapi.yml
  type: apiKey
slug: odie-pet-insurance-authentication
source_filename: odie-pet-insurance-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/odie-pet-insurance-insurance-service-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: X-API-KEY\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  description: You will need an API key to use this API, please contact your Odie contact for\n    this. You will be issued with an API key for SANDBOX access at first, all quotes, policies,\n    etc created with this key will be in sandbox mode. Once you are ready to launch, we will\n    issue you with another API key for LIVE mode.\n  sources:\n  - openapi/odie-pet-insurance-insurance-service-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/odie-pet-insurance/authentication/odie-pet-insurance-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Insurance
- Pets
- Health
- Wellness
- United States
---
