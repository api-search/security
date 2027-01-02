---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: trustrace-company-settings-api-openapi.yml
  format: yaml
  label: TrusTrace Company Settings API
  slug: trustrace-company-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-company-settings-api-openapi.yml
- filename: trustrace-custom-risk-entities-api-openapi.yml
  format: yaml
  label: TrusTrace Custom Risk Entities API
  slug: trustrace-custom-risk-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-custom-risk-entities-api-openapi.yml
- filename: trustrace-data-collection-requests-api-openapi.yml
  format: yaml
  label: TrusTrace Data Collection Requests API
  slug: trustrace-data-collection-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-data-collection-requests-api-openapi.yml
- filename: trustrace-facilities-api-openapi.yml
  format: yaml
  label: TrusTrace Facilities API
  slug: trustrace-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-facilities-api-openapi.yml
- filename: trustrace-get-api-key-info-api-openapi.yml
  format: yaml
  label: TrusTrace Get Api Key Info API
  slug: trustrace-get-api-key-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-get-api-key-info-api-openapi.yml
- filename: trustrace-health-api-openapi.yml
  format: yaml
  label: TrusTrace Health API
  slug: trustrace-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-health-api-openapi.yml
- filename: trustrace-managed-facilities-api-openapi.yml
  format: yaml
  label: TrusTrace Managed Facilities API
  slug: trustrace-managed-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-managed-facilities-api-openapi.yml
- filename: trustrace-materials-api-openapi.yml
  format: yaml
  label: TrusTrace Materials API
  slug: trustrace-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-materials-api-openapi.yml
- filename: trustrace-metadata-api-openapi.yml
  format: yaml
  label: TrusTrace Metadata API
  slug: trustrace-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-metadata-api-openapi.yml
- filename: trustrace-purchase-orders-api-openapi.yml
  format: yaml
  label: TrusTrace Purchase Orders API
  slug: trustrace-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-purchase-orders-api-openapi.yml
- filename: trustrace-styles-api-openapi.yml
  format: yaml
  label: TrusTrace Styles API
  slug: trustrace-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-styles-api-openapi.yml
- filename: trustrace-supplier-facilities-api-openapi.yml
  format: yaml
  label: TrusTrace Supplier Facilities API
  slug: trustrace-supplier-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-supplier-facilities-api-openapi.yml
- filename: trustrace-suppliers-api-openapi.yml
  format: yaml
  label: TrusTrace Suppliers API
  slug: trustrace-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-suppliers-api-openapi.yml
- filename: trustrace-users-api-openapi.yml
  format: yaml
  label: TrusTrace Users API
  slug: trustrace-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-users-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TrusTrace Authentication
name_suffix: Authentication
oauth_flows: []
overview: TrusTrace secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TrusTrace
provider_slug: trustrace
scheme_count: 1
schemes:
- description: API token found under Company Settings > API Settings in the TrusTrace web app (per the OpenAPI info.description).
  in: header
  name: ApiKey
  parameter: x-api-key
  sources:
  - openapi/trustrace-openapi.yml
  type: apiKey
slug: trustrace-authentication
source_filename: trustrace-authentication.yml
source_heading: Authentication Profile
source_url: openapi/trustrace-openapi.yml
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.trustrace.com/partners/version3.yml\nsources:\n- openapi/trustrace-openapi.yml\n- https://support.trustrace.com/en/support/solutions/articles/44002530136-frequently-asked-questions\ndocs: https://api.trustrace.com/partners/docs\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: API token found under Company Settings > API Settings in the TrusTrace web app (per the OpenAPI info.description).\n  sources:\n  - openapi/trustrace-openapi.yml\nprovisioning:\n  self_serve: false\n  text: 'How to get API enabled for my account? Reach out to TrusTrace support'\n  key_guide: https://support.trustrace.com/en/support/solutions/articles/44002358012\n  key_guide_note: The \"Generating API Keys\" support article redirects to a Freshdesk login (HTTP 302 to login_required) and could not be read.\nmultiple_tokens: A brand can hold\
  \ more than one API token; rate limiting is shared across them (https://support.trustrace.com/en/support/solutions/articles/44002496462).\nenvironments:\n- name: production\n  base_url: https://api.trustrace.com/partners/v3\n- name: training\n  base_url: https://api.trustrace.training/partners/v3\noauth: not offered\n"
source_yaml_url: https://artifacts.apis.io/trustrace/authentication/trustrace-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Supply Chain
- Traceability
- Compliance
- Sustainability
- Responsible Sourcing
- Risk Management
- Software-as-a-Service
---
