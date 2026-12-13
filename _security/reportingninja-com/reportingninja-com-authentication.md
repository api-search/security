---
anonymous_access: false
api_key_in: []
api_specs:
- filename: reportingninja-com-brand-templates-api-openapi.yml
  format: yaml
  label: Reporting Ninja Brand Templates API
  slug: reportingninja-com-brand-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-brand-templates-api-openapi.yml
- filename: reportingninja-com-calculated-metrics-api-openapi.yml
  format: yaml
  label: Reporting Ninja Calculated Metrics API
  slug: reportingninja-com-calculated-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-calculated-metrics-api-openapi.yml
- filename: reportingninja-com-capabilities-api-openapi.yml
  format: yaml
  label: Reporting Ninja Capabilities API
  slug: reportingninja-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-capabilities-api-openapi.yml
- filename: reportingninja-com-catalog-api-openapi.yml
  format: yaml
  label: Reporting Ninja Catalog API
  slug: reportingninja-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-catalog-api-openapi.yml
- filename: reportingninja-com-connections-api-openapi.yml
  format: yaml
  label: Reporting Ninja Connections API
  slug: reportingninja-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-connections-api-openapi.yml
- filename: reportingninja-com-email-templates-api-openapi.yml
  format: yaml
  label: Reporting Ninja Email Templates API
  slug: reportingninja-com-email-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-email-templates-api-openapi.yml
- filename: reportingninja-com-fields-api-openapi.yml
  format: yaml
  label: Reporting Ninja Fields API
  slug: reportingninja-com-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-fields-api-openapi.yml
- filename: reportingninja-com-filters-api-openapi.yml
  format: yaml
  label: Reporting Ninja Filters API
  slug: reportingninja-com-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-filters-api-openapi.yml
- filename: reportingninja-com-integrations-api-openapi.yml
  format: yaml
  label: Reporting Ninja Integrations API
  slug: reportingninja-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-integrations-api-openapi.yml
- filename: reportingninja-com-language-files-api-openapi.yml
  format: yaml
  label: Reporting Ninja Language Files API
  slug: reportingninja-com-language-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-language-files-api-openapi.yml
- filename: reportingninja-com-portal-views-api-openapi.yml
  format: yaml
  label: Reporting Ninja Portal Views API
  slug: reportingninja-com-portal-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-portal-views-api-openapi.yml
- filename: reportingninja-com-query-api-openapi.yml
  format: yaml
  label: Reporting Ninja Query API
  slug: reportingninja-com-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-query-api-openapi.yml
- filename: reportingninja-com-reports-api-openapi.yml
  format: yaml
  label: Reporting Ninja Reports API
  slug: reportingninja-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-reports-api-openapi.yml
- filename: reportingninja-com-schedules-api-openapi.yml
  format: yaml
  label: Reporting Ninja Schedules API
  slug: reportingninja-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-schedules-api-openapi.yml
- filename: reportingninja-com-sections-api-openapi.yml
  format: yaml
  label: Reporting Ninja Sections API
  slug: reportingninja-com-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-sections-api-openapi.yml
- filename: reportingninja-com-snapshots-api-openapi.yml
  format: yaml
  label: Reporting Ninja Snapshots API
  slug: reportingninja-com-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-snapshots-api-openapi.yml
- filename: reportingninja-com-users-api-openapi.yml
  format: yaml
  label: Reporting Ninja Users API
  slug: reportingninja-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-users-api-openapi.yml
- filename: reportingninja-com-widgets-api-openapi.yml
  format: yaml
  label: Reporting Ninja Widgets API
  slug: reportingninja-com-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reportingninja-com/openapi/reportingninja-com-widgets-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Reporting Ninja Authentication
name_suffix: Authentication
oauth_flows: []
overview: Reporting Ninja secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Reporting Ninja
provider_slug: reportingninja-com
scheme_count: 1
schemes:
- description: Your Reporting Ninja public API key, obtained from the REST API tab in the app.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/reportingninja-com-openapi.json
  type: http
slug: reportingninja-com-authentication
source_filename: reportingninja-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/reportingninja-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Your Reporting Ninja public API key, obtained from the REST API tab in the app.\n  sources:\n  - openapi/reportingninja-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/reportingninja-com/authentication/reportingninja-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Marketing Reporting
- AI reporting
- Data Integration
- White Label
- Client Portal
- Cross‑channel reporting
---
