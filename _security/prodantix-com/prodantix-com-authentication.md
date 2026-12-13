---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: prodantix-com-analytics-api-openapi.yml
  format: yaml
  label: Prodantix Analytics API
  slug: prodantix-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-analytics-api-openapi.yml
- filename: prodantix-com-billing-api-openapi.yml
  format: yaml
  label: Prodantix Billing API
  slug: prodantix-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-billing-api-openapi.yml
- filename: prodantix-com-campaigns-api-openapi.yml
  format: yaml
  label: Prodantix Campaigns API
  slug: prodantix-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-campaigns-api-openapi.yml
- filename: prodantix-com-channels-api-openapi.yml
  format: yaml
  label: Prodantix Channels API
  slug: prodantix-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-channels-api-openapi.yml
- filename: prodantix-com-cohorts-api-openapi.yml
  format: yaml
  label: Prodantix Cohorts API
  slug: prodantix-com-cohorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-cohorts-api-openapi.yml
- filename: prodantix-com-company-api-openapi.yml
  format: yaml
  label: Prodantix Company API
  slug: prodantix-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-company-api-openapi.yml
- filename: prodantix-com-conversations-api-openapi.yml
  format: yaml
  label: Prodantix Conversations API
  slug: prodantix-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-conversations-api-openapi.yml
- filename: prodantix-com-deals-api-openapi.yml
  format: yaml
  label: Prodantix Deals API
  slug: prodantix-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-deals-api-openapi.yml
- filename: prodantix-com-email-api-openapi.yml
  format: yaml
  label: Prodantix Email API
  slug: prodantix-com-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-email-api-openapi.yml
- filename: prodantix-com-events-api-openapi.yml
  format: yaml
  label: Prodantix Events API
  slug: prodantix-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-events-api-openapi.yml
- filename: prodantix-com-guides-api-openapi.yml
  format: yaml
  label: Prodantix Guides API
  slug: prodantix-com-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-guides-api-openapi.yml
- filename: prodantix-com-integrations-api-openapi.yml
  format: yaml
  label: Prodantix Integrations API
  slug: prodantix-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-integrations-api-openapi.yml
- filename: prodantix-com-marketing-emails-api-openapi.yml
  format: yaml
  label: Prodantix Marketing Emails API
  slug: prodantix-com-marketing-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-marketing-emails-api-openapi.yml
- filename: prodantix-com-marketing-events-api-openapi.yml
  format: yaml
  label: Prodantix Marketing Events API
  slug: prodantix-com-marketing-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-marketing-events-api-openapi.yml
- filename: prodantix-com-messenger-api-openapi.yml
  format: yaml
  label: Prodantix Messenger API
  slug: prodantix-com-messenger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-messenger-api-openapi.yml
- filename: prodantix-com-people-api-openapi.yml
  format: yaml
  label: Prodantix People API
  slug: prodantix-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-people-api-openapi.yml
- filename: prodantix-com-surveys-api-openapi.yml
  format: yaml
  label: Prodantix Surveys API
  slug: prodantix-com-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-surveys-api-openapi.yml
- filename: prodantix-com-tickets-api-openapi.yml
  format: yaml
  label: Prodantix Tickets API
  slug: prodantix-com-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-tickets-api-openapi.yml
- filename: prodantix-com-workflows-api-openapi.yml
  format: yaml
  label: Prodantix Workflows API
  slug: prodantix-com-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodantix-com/openapi/prodantix-com-workflows-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Prodantix Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prodantix secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Prodantix
provider_slug: prodantix-com
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: An end-user access token.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/prodantix-com-openapi.json
  type: http
- description: HMAC signature over the raw request body, verified against a shared secret.
  in: header
  name: billingSignature
  parameter: bomdisoft-billing-signature
  sources:
  - openapi/prodantix-com-openapi.json
  type: apiKey
slug: prodantix-com-authentication
source_filename: prodantix-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/prodantix-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: An end-user access token.\n  sources:\n  - openapi/prodantix-com-openapi.json\n- name: billingSignature\n  type: apiKey\n  in: header\n  parameter: bomdisoft-billing-signature\n  description: HMAC signature over the raw request body, verified against a shared secret.\n  sources:\n  - openapi/prodantix-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/prodantix-com/authentication/prodantix-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- CRM
- Marketing
- Analytics
- Customer Engagement
- Feature Flags
- Software-as-a-Service
---
