---
anonymous_access: false
api_key_in: []
api_specs:
- filename: weekday-account-api-openapi.yml
  format: yaml
  label: Weekday Account API
  slug: weekday-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weekday/openapi/weekday-account-api-openapi.yml
- filename: weekday-contact-apis-api-openapi.yml
  format: yaml
  label: Weekday Contact APIs API
  slug: weekday-contact-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weekday/openapi/weekday-contact-apis-api-openapi.yml
- filename: weekday-fetchpersonalemail-api-openapi.yml
  format: yaml
  label: Weekday Fetch Personal Email API
  slug: weekday-fetchpersonalemail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weekday/openapi/weekday-fetchpersonalemail-api-openapi.yml
- filename: weekday-fetchphonenumber-api-openapi.yml
  format: yaml
  label: Weekday Fetch Phone Number API
  slug: weekday-fetchphonenumber-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weekday/openapi/weekday-fetchphonenumber-api-openapi.yml
- filename: weekday-check-balance-api-openapi.yml
  format: yaml
  label: Weekday Check Balance API
  slug: weekday-check-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weekday/openapi/weekday-check-balance-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Weekday Authentication
name_suffix: Authentication
oauth_flows: []
overview: Weekday secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Weekday
provider_slug: weekday
scheme_count: 1
schemes:
- format: Bearer <token>
  header: Authorization
  name: bearerAuth
  obtain: Book a demo (https://www.weekday.works/book-demo) to get API access; the API is available on paid plans, by invitation. Once you have access, open API in your account menu on the Weekday platform and copy your API token.
  scheme: bearer
  self_serve: false
  sources:
  - openapi/weekday-openapi.yml
  - https://docs.weekday.works/api-reference/introduction
  type: http
slug: weekday-authentication
source_filename: weekday-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.weekday.works/api-reference/introduction\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/weekday-openapi.yml\n  - https://docs.weekday.works/api-reference/introduction\n  header: Authorization\n  format: Bearer <token>\n  obtain: Book a demo (https://www.weekday.works/book-demo) to get API access; the\n    API is available on paid plans, by invitation. Once you have access, open API\n    in your account menu on the Weekday platform and copy your API token.\n  self_serve: false\ndocs: https://docs.weekday.works/api-reference/introduction\n"
source_yaml_url: https://artifacts.apis.io/weekday/authentication/weekday-authentication.yml
summary_line: http · 1 scheme
tags:
- Recruiting
- AI Recruiting
- Talent Marketplace
- Outbound sourcing
- Hiring tools
- Contact Enrichment
---
