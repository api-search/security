---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: 1clickimpact-com-account-api-openapi.yml
  format: yaml
  label: 1ClickImpact Account API
  slug: 1clickimpact-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-account-api-openapi.yml
- filename: 1clickimpact-com-ai-energy-api-openapi.yml
  format: yaml
  label: 1ClickImpact AI Energy API
  slug: 1clickimpact-com-ai-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-ai-energy-api-openapi.yml
- filename: 1clickimpact-com-impact-actions-api-openapi.yml
  format: yaml
  label: 1ClickImpact Impact Actions API
  slug: 1clickimpact-com-impact-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-impact-actions-api-openapi.yml
- filename: 1clickimpact-com-impact-data-api-openapi.yml
  format: yaml
  label: 1ClickImpact Impact Data API
  slug: 1clickimpact-com-impact-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-impact-data-api-openapi.yml
- filename: 1clickimpact-com-projects-api-openapi.yml
  format: yaml
  label: 1ClickImpact Projects API
  slug: 1clickimpact-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-projects-api-openapi.yml
- filename: 1clickimpact-com-records-api-openapi.yml
  format: yaml
  label: 1ClickImpact Records API
  slug: 1clickimpact-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-records-api-openapi.yml
- filename: 1clickimpact-com-tracking-api-openapi.yml
  format: yaml
  label: 1ClickImpact Tracking API
  slug: 1clickimpact-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-tracking-api-openapi.yml
- filename: 1clickimpact-com-webhooks-api-openapi.yml
  format: yaml
  label: 1ClickImpact Webhooks API
  slug: 1clickimpact-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-webhooks-api-openapi.yml
- filename: 1clickimpact-com-website-carbon-api-openapi.yml
  format: yaml
  label: 1ClickImpact Website Carbon API
  slug: 1clickimpact-com-website-carbon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickimpact-com/openapi/1clickimpact-com-website-carbon-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: 1ClickImpact Authentication
name_suffix: Authentication
oauth_flows: []
overview: 1ClickImpact secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: 1ClickImpact
provider_slug: 1clickimpact-com
scheme_count: 1
schemes:
- description: API key obtained from your 1ClickImpact dashboard.
  environments:
    production: https://api.1clickimpact.com
    sandbox: https://sandbox.1clickimpact.com
  in: header
  key_prefixes:
    production: live_
    sandbox: test_
  name: ApiKeyAuth
  notes:
  - Sandbox environment (test mode) secret keys are different from the production environment (live mode) secret keys.
  - All API requests must be made over HTTPS. Calls made over plain HTTP will fail.
  parameter: x-api-key
  sources:
  - openapi/1clickimpact-com-openapi.yml
  - https://docs.1clickimpact.com/authentication
  type: apiKey
slug: 1clickimpact-com-authentication
source_filename: 1clickimpact-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://docs.1clickimpact.com/authentication\ndocs: https://docs.1clickimpact.com/authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: API key obtained from your 1ClickImpact dashboard.\n  key_prefixes:\n    sandbox: test_\n    production: live_\n  environments:\n    sandbox: https://sandbox.1clickimpact.com\n    production: https://api.1clickimpact.com\n  notes:\n  - Sandbox environment (test mode) secret keys are different from the production environment (live mode) secret keys.\n  - All API requests must be made over HTTPS. Calls made over plain HTTP will fail.\n  sources:\n  - openapi/1clickimpact-com-openapi.yml\n  - https://docs.1clickimpact.com/authentication\n"
source_yaml_url: https://artifacts.apis.io/1clickimpact-com/authentication/1clickimpact-com-authentication.yml
summary_line: apiKey · header ApiKeyAuth · 1 scheme
tags:
- Company
- Sustainability
- Carbon Offsetting
- Tree Planting
- Climate
- ESG
- Donations
- Impact Tracking
---
