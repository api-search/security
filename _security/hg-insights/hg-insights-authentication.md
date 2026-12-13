---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hg-insights-catalog-api-openapi.yml
  format: yaml
  label: HG Insights Catalog API
  slug: hg-insights-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-catalog-api-openapi.yml
- filename: hg-insights-companies-api-openapi.yml
  format: yaml
  label: HG Insights Companies API
  slug: hg-insights-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-companies-api-openapi.yml
- filename: hg-insights-contacts-api-openapi.yml
  format: yaml
  label: HG Insights Contacts API
  slug: hg-insights-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-contacts-api-openapi.yml
- filename: hg-insights-contracts-api-openapi.yml
  format: yaml
  label: HG Insights Contracts API
  slug: hg-insights-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-contracts-api-openapi.yml
- filename: hg-insights-credits-api-openapi.yml
  format: yaml
  label: HG Insights Credits API
  slug: hg-insights-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-credits-api-openapi.yml
- filename: hg-insights-industries-api-openapi.yml
  format: yaml
  label: HG Insights Industries API
  slug: hg-insights-industries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-industries-api-openapi.yml
- filename: hg-insights-intent-api-openapi.yml
  format: yaml
  label: HG Insights Intent API
  slug: hg-insights-intent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-intent-api-openapi.yml
- filename: hg-insights-mentions-api-openapi.yml
  format: yaml
  label: HG Insights Mentions API
  slug: hg-insights-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-mentions-api-openapi.yml
- filename: hg-insights-products-api-openapi.yml
  format: yaml
  label: HG Insights Products API
  slug: hg-insights-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-products-api-openapi.yml
- filename: hg-insights-scoring-api-openapi.yml
  format: yaml
  label: HG Insights Scoring API
  slug: hg-insights-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-scoring-api-openapi.yml
- filename: hg-insights-time-series-api-openapi.yml
  format: yaml
  label: HG Insights Time Series API
  slug: hg-insights-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-time-series-api-openapi.yml
auth_types: []
description: Authentication uses an API key passed as a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: HG Insights Authentication
name_suffix: Authentication
oauth_flows: []
overview: HG Insights declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: HG Insights
provider_slug: hg-insights
scheme_count: 1
schemes:
- evidence: 'Include your API key in the `Authorization` header of every request:'
  header: Authorization
  how_to_obtain: Log in to your account at https://admin.hginsights.com — you must be an **admin** to generate API keys; then navigate to Settings > API Keys, click **Create API Key**, give it a name and copy the key.
  location: header
  name: Bearer
  type: http-bearer
slug: hg-insights-authentication
source_filename: hg-insights-authentication.yml
source_heading: Authentication Profile
source_url: https://data-docs.hginsights.com/v2/guides/authentication.md
source_yaml: "generated: '2026-12-03'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://data-docs.hginsights.com/v2/guides/authentication.md\nsources:\n- https://data-docs.hginsights.com/v2/guides/authentication.md\n- https://data-docs.hginsights.com/v2/guides/test-api-key.md\n- https://help.hginsights.com/docs/onboarding-company-context-1\ndescription: Authentication uses an API key passed as a Bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Include your API key in the `Authorization` header of every request:'\n  location: header\n  header: Authorization\n  how_to_obtain: Log in to your account at https://admin.hginsights.com — you must be an **admin** to generate API keys; then navigate to Settings\n    > API Keys, click **Create API Key**, give it a name and copy the key.\ndocs: https://data-docs.hginsights.com/v2/guides/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/hg-insights/authentication/hg-insights-authentication.yml
summary_line: 1 scheme
tags:
- Company
- B2B
- Data
- Intelligence
- Marketing
---
