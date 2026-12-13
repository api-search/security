---
anonymous_access: false
api_key_in: []
api_specs:
- filename: volanea-com-billing-api-openapi.yml
  format: yaml
  label: Volanea Billing API
  slug: volanea-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-billing-api-openapi.yml
- filename: volanea-com-campaigns-api-openapi.yml
  format: yaml
  label: Volanea Campaigns API
  slug: volanea-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-campaigns-api-openapi.yml
- filename: volanea-com-contacts-api-openapi.yml
  format: yaml
  label: Volanea Contacts API
  slug: volanea-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-contacts-api-openapi.yml
- filename: volanea-com-domains-api-openapi.yml
  format: yaml
  label: Volanea Domains API
  slug: volanea-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-domains-api-openapi.yml
- filename: volanea-com-emails-api-openapi.yml
  format: yaml
  label: Volanea Emails API
  slug: volanea-com-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-emails-api-openapi.yml
- filename: volanea-com-events-api-openapi.yml
  format: yaml
  label: Volanea Events API
  slug: volanea-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-events-api-openapi.yml
- filename: volanea-com-inbound-api-openapi.yml
  format: yaml
  label: Volanea Inbound API
  slug: volanea-com-inbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-inbound-api-openapi.yml
- filename: volanea-com-inboxes-api-openapi.yml
  format: yaml
  label: Volanea Inboxes API
  slug: volanea-com-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-inboxes-api-openapi.yml
- filename: volanea-com-internal-api-openapi.yml
  format: yaml
  label: Volanea Internal API
  slug: volanea-com-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-internal-api-openapi.yml
- filename: volanea-com-meta-api-openapi.yml
  format: yaml
  label: Volanea Meta API
  slug: volanea-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-meta-api-openapi.yml
- filename: volanea-com-segments-api-openapi.yml
  format: yaml
  label: Volanea Segments API
  slug: volanea-com-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-segments-api-openapi.yml
- filename: volanea-com-send-api-openapi.yml
  format: yaml
  label: Volanea Send API
  slug: volanea-com-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-send-api-openapi.yml
- filename: volanea-com-stats-api-openapi.yml
  format: yaml
  label: Volanea Stats API
  slug: volanea-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-stats-api-openapi.yml
- filename: volanea-com-suppressions-api-openapi.yml
  format: yaml
  label: Volanea Suppressions API
  slug: volanea-com-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-suppressions-api-openapi.yml
- filename: volanea-com-templates-api-openapi.yml
  format: yaml
  label: Volanea Templates API
  slug: volanea-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-templates-api-openapi.yml
- filename: volanea-com-verify-api-openapi.yml
  format: yaml
  label: Volanea Verify API
  slug: volanea-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-verify-api-openapi.yml
- filename: volanea-com-webhooks-api-openapi.yml
  format: yaml
  label: Volanea Webhooks API
  slug: volanea-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-webhooks-api-openapi.yml
- filename: volanea-com-workflows-api-openapi.yml
  format: yaml
  label: Volanea Workflows API
  slug: volanea-com-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volanea-com/openapi/volanea-com-workflows-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Volanea Authentication
name_suffix: Authentication
oauth_flows: []
overview: Volanea secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Volanea
provider_slug: volanea-com
scheme_count: 1
schemes:
- description: Project API key. Use `sk_…` (secret) or `sk_test_…` (test) for server-side endpoints; `pk_…` (public) is accepted only by `POST /v1/events`.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/volanea-com-openapi.json
  type: http
slug: volanea-com-authentication
source_filename: volanea-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/volanea-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Project API key. Use `sk_…` (secret) or `sk_test_…` (test) for server-side endpoints;\n    `pk_…` (public) is accepted only by `POST /v1/events`.\n  sources:\n  - openapi/volanea-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/volanea-com/authentication/volanea-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Email
- Transactional
- Software-as-a-Service
- AmazonSES
---
