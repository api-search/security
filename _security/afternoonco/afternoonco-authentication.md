---
anonymous_access: false
api_key_in: []
api_specs:
- filename: afternoonco-ai-router-api-openapi.yml
  format: yaml
  label: Afternoon.co AI router API
  slug: afternoonco-ai-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-ai-router-api-openapi.yml
- filename: afternoonco-catalogs-api-openapi.yml
  format: yaml
  label: Afternoon.co Catalogs API
  slug: afternoonco-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-catalogs-api-openapi.yml
- filename: afternoonco-credit-pack-checkout-links-api-openapi.yml
  format: yaml
  label: Afternoon.co Credit pack checkout links API
  slug: afternoonco-credit-pack-checkout-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-credit-pack-checkout-links-api-openapi.yml
- filename: afternoonco-credit-packs-api-openapi.yml
  format: yaml
  label: Afternoon.co Credit packs API
  slug: afternoonco-credit-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-credit-packs-api-openapi.yml
- filename: afternoonco-customers-api-openapi.yml
  format: yaml
  label: Afternoon.co Customers API
  slug: afternoonco-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-customers-api-openapi.yml
- filename: afternoonco-events-api-openapi.yml
  format: yaml
  label: Afternoon.co Events API
  slug: afternoonco-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-events-api-openapi.yml
- filename: afternoonco-invoices-api-openapi.yml
  format: yaml
  label: Afternoon.co Invoices API
  slug: afternoonco-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-invoices-api-openapi.yml
- filename: afternoonco-models-api-openapi.yml
  format: yaml
  label: Afternoon.co Models API
  slug: afternoonco-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-models-api-openapi.yml
- filename: afternoonco-plan-catalogs-api-openapi.yml
  format: yaml
  label: Afternoon.co Plan catalogs API
  slug: afternoonco-plan-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-plan-catalogs-api-openapi.yml
- filename: afternoonco-plan-credit-grant-policies-api-openapi.yml
  format: yaml
  label: Afternoon.co Plan credit grant policies API
  slug: afternoonco-plan-credit-grant-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-plan-credit-grant-policies-api-openapi.yml
- filename: afternoonco-plan-credit-packs-api-openapi.yml
  format: yaml
  label: Afternoon.co Plan credit packs API
  slug: afternoonco-plan-credit-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-plan-credit-packs-api-openapi.yml
- filename: afternoonco-plan-fees-api-openapi.yml
  format: yaml
  label: Afternoon.co Plan fees API
  slug: afternoonco-plan-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-plan-fees-api-openapi.yml
- filename: afternoonco-plans-api-openapi.yml
  format: yaml
  label: Afternoon.co Plans API
  slug: afternoonco-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-plans-api-openapi.yml
- filename: afternoonco-pricing-unit-conversion-rates-api-openapi.yml
  format: yaml
  label: Afternoon.co Pricing unit conversion rates API
  slug: afternoonco-pricing-unit-conversion-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-pricing-unit-conversion-rates-api-openapi.yml
- filename: afternoonco-pricing-units-api-openapi.yml
  format: yaml
  label: Afternoon.co Pricing units API
  slug: afternoonco-pricing-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-pricing-units-api-openapi.yml
- filename: afternoonco-responses-api-openapi.yml
  format: yaml
  label: Afternoon.co Responses API
  slug: afternoonco-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-responses-api-openapi.yml
- filename: afternoonco-subscription-signup-links-api-openapi.yml
  format: yaml
  label: Afternoon.co Subscription Signup Links API
  slug: afternoonco-subscription-signup-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-subscription-signup-links-api-openapi.yml
- filename: afternoonco-subscriptions-api-openapi.yml
  format: yaml
  label: Afternoon.co Subscriptions API
  slug: afternoonco-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-subscriptions-api-openapi.yml
- filename: afternoonco-chat-completions-api-openapi.yml
  format: yaml
  label: Afternoon.co Chat Completions API
  slug: afternoonco-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afternoonco/openapi/afternoonco-chat-completions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Afternoon.co Authentication
name_suffix: Authentication
oauth_flows: []
overview: Afternoon.co secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Afternoon.co
provider_slug: afternoonco
scheme_count: 1
schemes:
- bearerFormat: API Key
  description: API key obtained from the Afternoon dashboard
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/afternoonco-openapi.json
  type: http
slug: afternoonco-authentication
source_filename: afternoonco-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: derived\nsource: openapi/afternoonco-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: API key obtained from the Afternoon dashboard\n  sources:\n  - openapi/afternoonco-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/afternoonco/authentication/afternoonco-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Accounting
- Bookkeeping
- Startups
- Finance
---
