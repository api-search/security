---
anonymous_access: false
api_key_in: []
api_specs:
- filename: siphox-health-biomarkers-api-openapi.yml
  format: yaml
  label: SiPhox Health Biomarkers API
  slug: siphox-health-biomarkers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-biomarkers-api-openapi.yml
- filename: siphox-health-credits-api-openapi.yml
  format: yaml
  label: SiPhox Health Credits API
  slug: siphox-health-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-credits-api-openapi.yml
- filename: siphox-health-customers-api-openapi.yml
  format: yaml
  label: SiPhox Health Customers API
  slug: siphox-health-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-customers-api-openapi.yml
- filename: siphox-health-kits-api-openapi.yml
  format: yaml
  label: SiPhox Health Kits API
  slug: siphox-health-kits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-kits-api-openapi.yml
- filename: siphox-health-orders-api-openapi.yml
  format: yaml
  label: SiPhox Health Orders API
  slug: siphox-health-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-orders-api-openapi.yml
- filename: siphox-health-public-api-api-openapi.yml
  format: yaml
  label: SiPhox Health Public API
  slug: siphox-health-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-public-api-api-openapi.yml
- filename: siphox-health-reports-api-openapi.yml
  format: yaml
  label: SiPhox Health Reports API
  slug: siphox-health-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-reports-api-openapi.yml
- filename: siphox-health-sai-chats-api-openapi.yml
  format: yaml
  label: SiPhox Health SAI Chats API
  slug: siphox-health-sai-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-sai-chats-api-openapi.yml
- filename: siphox-health-sai-settings-api-openapi.yml
  format: yaml
  label: SiPhox Health SAI Settings API
  slug: siphox-health-sai-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-sai-settings-api-openapi.yml
- filename: siphox-health-sai-upsells-api-openapi.yml
  format: yaml
  label: SiPhox Health SAI Upsells API
  slug: siphox-health-sai-upsells-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-sai-upsells-api-openapi.yml
- filename: siphox-health-sandbox-api-openapi.yml
  format: yaml
  label: SiPhox Health Sandbox API
  slug: siphox-health-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-sandbox-api-openapi.yml
- filename: siphox-health-webhooks-api-openapi.yml
  format: yaml
  label: SiPhox Health Webhooks API
  slug: siphox-health-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-webhooks-api-openapi.yml
auth_types: []
description: Authentication schemes for SiPhox Health API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SiPhox Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: SiPhox Health declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SiPhox Health
provider_slug: siphox-health
scheme_count: 1
schemes:
- evidence: The SiPhox API authenticates requests with an API token passed in the Authorization header.
  header: Authorization
  how_to_obtain: Generate and rotate both tokens from the API Integration section of the admin dashboard.
  location: header
  name: Authorization
  type: apiKey
slug: siphox-health-authentication
source_filename: siphox-health-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.siphoxhealth.com/get-started/authentication
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.siphoxhealth.com/get-started/authentication\nsources:\n- https://docs.siphoxhealth.com/get-started/authentication\n- https://docs.siphoxhealth.com/api-reference/endpoints/verify-an-api-token\n- https://docs.siphoxhealth.com/get-started/quickstart\ndescription: Authentication schemes for SiPhox Health API\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: The SiPhox API authenticates requests with an API token passed in the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate and rotate both tokens from the API Integration section of the admin dashboard.\nnote: No OAuth2, http-bearer, http-basic, jwt, hmac, mtls, or other schemes are documented.\ndocs: https://docs.siphoxhealth.com/get-started/authentication\n"
source_yaml_url: https://artifacts.apis.io/siphox-health/authentication/siphox-health-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Healthcare
- Blood Testing
- Diagnostics
- Lab Testing
- Biomarkers
- Digital Health
- Wearables
- White Label
- Webhook
---
