---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: appstruct-cloud-analytics-api-openapi.yml
  format: yaml
  label: AppStruct Analytics API
  slug: appstruct-cloud-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-analytics-api-openapi.yml
- filename: appstruct-cloud-channels-api-openapi.yml
  format: yaml
  label: AppStruct Channels API
  slug: appstruct-cloud-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-channels-api-openapi.yml
- filename: appstruct-cloud-checks-api-openapi.yml
  format: yaml
  label: AppStruct Checks API
  slug: appstruct-cloud-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-checks-api-openapi.yml
- filename: appstruct-cloud-documents-api-openapi.yml
  format: yaml
  label: AppStruct Documents API
  slug: appstruct-cloud-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-documents-api-openapi.yml
- filename: appstruct-cloud-media-api-openapi.yml
  format: yaml
  label: AppStruct Media API
  slug: appstruct-cloud-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-media-api-openapi.yml
- filename: appstruct-cloud-posts-api-openapi.yml
  format: yaml
  label: AppStruct Posts API
  slug: appstruct-cloud-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-posts-api-openapi.yml
- filename: appstruct-cloud-presentations-api-openapi.yml
  format: yaml
  label: AppStruct Presentations API
  slug: appstruct-cloud-presentations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-presentations-api-openapi.yml
- filename: appstruct-cloud-publishing-api-openapi.yml
  format: yaml
  label: AppStruct Publishing API
  slug: appstruct-cloud-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-publishing-api-openapi.yml
- filename: appstruct-cloud-reports-api-openapi.yml
  format: yaml
  label: AppStruct Reports API
  slug: appstruct-cloud-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-reports-api-openapi.yml
- filename: appstruct-cloud-sites-api-openapi.yml
  format: yaml
  label: AppStruct Sites API
  slug: appstruct-cloud-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-sites-api-openapi.yml
- filename: appstruct-cloud-spreadsheets-api-openapi.yml
  format: yaml
  label: AppStruct Spreadsheets API
  slug: appstruct-cloud-spreadsheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-spreadsheets-api-openapi.yml
- filename: appstruct-cloud-values-api-openapi.yml
  format: yaml
  label: AppStruct Values API
  slug: appstruct-cloud-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-values-api-openapi.yml
- filename: appstruct-cloud-drafts-api-openapi.yml
  format: yaml
  label: AppStruct Drafts API
  slug: appstruct-cloud-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-drafts-api-openapi.yml
- filename: appstruct-cloud-editing-api-openapi.yml
  format: yaml
  label: AppStruct Editing API
  slug: appstruct-cloud-editing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-editing-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: AppStruct Authentication
name_suffix: Authentication
oauth_flows: []
overview: AppStruct secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AppStruct
provider_slug: appstruct-cloud
scheme_count: 2
schemes:
- bearerFormat: API key
  description: Your Docs API key, e.g. ak_live_… (also accepted in the x-api-key header).
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/appstruct-cloud-docs-openapi.yml
  - openapi/appstruct-cloud-seo-openapi.yml
  - openapi/appstruct-cloud-sheets-openapi.yml
  - openapi/appstruct-cloud-slides-openapi.yml
  - openapi/appstruct-cloud-social-openapi.yml
  type: http
- description: 'Your Docs API key, as an alternative to Authorization: Bearer.'
  in: header
  name: ApiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/appstruct-cloud-docs-openapi.yml
  - openapi/appstruct-cloud-sheets-openapi.yml
  - openapi/appstruct-cloud-slides-openapi.yml
  type: apiKey
slug: appstruct-cloud-authentication
source_filename: appstruct-cloud-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/appstruct-cloud-docs-openapi.yml, openapi/appstruct-cloud-seo-openapi.yml, openapi/appstruct-cloud-sheets-openapi.yml,\n  openapi/appstruct-cloud-slides-openapi.yml, openapi/appstruct-cloud-social-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: API key\n  description: Your Docs API key, e.g. ak_live_… (also accepted in the x-api-key header).\n  sources:\n  - openapi/appstruct-cloud-docs-openapi.yml\n  - openapi/appstruct-cloud-seo-openapi.yml\n  - openapi/appstruct-cloud-sheets-openapi.yml\n  - openapi/appstruct-cloud-slides-openapi.yml\n  - openapi/appstruct-cloud-social-openapi.yml\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 'Your Docs API key, as an alternative to Authorization: Bearer.'\n  sources:\n  - openapi/appstruct-cloud-docs-openapi.yml\n  - openapi/appstruct-cloud-sheets-openapi.yml\n\
  \  - openapi/appstruct-cloud-slides-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/appstruct-cloud/authentication/appstruct-cloud-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- App Builder
- No-Code
- Workspace
- Documents
- Spreadsheets
- Presentations
- Social Media
- SEO
- MCP
---
