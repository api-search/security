---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rows-page-billing-api-openapi.yml
  format: yaml
  label: Rows.page Billing API
  slug: rows-page-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-billing-api-openapi.yml
- filename: rows-page-datasets-api-openapi.yml
  format: yaml
  label: Rows.page Datasets API
  slug: rows-page-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-datasets-api-openapi.yml
- filename: rows-page-events-api-openapi.yml
  format: yaml
  label: Rows.page Events API
  slug: rows-page-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-events-api-openapi.yml
- filename: rows-page-fetch-api-openapi.yml
  format: yaml
  label: Rows.page Fetch API
  slug: rows-page-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-fetch-api-openapi.yml
- filename: rows-page-health-api-openapi.yml
  format: yaml
  label: Rows.page Health API
  slug: rows-page-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-health-api-openapi.yml
- filename: rows-page-interest-api-openapi.yml
  format: yaml
  label: Rows.page Interest API
  slug: rows-page-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-interest-api-openapi.yml
- filename: rows-page-keys-api-openapi.yml
  format: yaml
  label: Rows.page Keys API
  slug: rows-page-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-keys-api-openapi.yml
- filename: rows-page-me-api-openapi.yml
  format: yaml
  label: Rows.page Me API
  slug: rows-page-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-me-api-openapi.yml
- filename: rows-page-push-api-openapi.yml
  format: yaml
  label: Rows.page Push API
  slug: rows-page-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-push-api-openapi.yml
- filename: rows-page-raw-api-openapi.yml
  format: yaml
  label: Rows.page Raw API
  slug: rows-page-raw-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-raw-api-openapi.yml
- filename: rows-page-rows-page-api-api-openapi.yml
  format: yaml
  label: Rows.page Rows.page API
  slug: rows-page-rows-page-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-rows-page-api-api-openapi.yml
- filename: rows-page-uploads-api-openapi.yml
  format: yaml
  label: Rows.page Uploads API
  slug: rows-page-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-uploads-api-openapi.yml
- filename: rows-page-v-n-api-openapi.yml
  format: yaml
  label: Rows.page V{n} API
  slug: rows-page-v-n-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rows-page/openapi/rows-page-v-n-api-openapi.yml
auth_types: []
description: Authentication for the Rows.page MCP server
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Rows.page Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rows.page declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Rows.page
provider_slug: rows-page
scheme_count: 2
schemes:
- evidence: Send the key as a bearer token or append ?apiKey= to the URL.
  header: Authorization
  how_to_obtain: Create a key on your account page . It's shown once.
  location: header
  name: Bearer token
  type: http-bearer
- evidence: Send the key as a bearer token or append ?apiKey= to the URL.
  how_to_obtain: Create a key on your account page . It's shown once.
  location: query
  name: apiKey query
  type: apiKey
slug: rows-page-authentication
source_filename: rows-page-authentication.yml
source_heading: Authentication Profile
source_url: https://rows.page/docs/mcp
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rows.page/docs/mcp\nsources:\n- https://rows.page/docs/mcp\ndescription: Authentication for the Rows.page MCP server\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Send the key as a bearer token or append ?apiKey= to the URL.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key on your account page . It's shown once.\n- type: apiKey\n  name: apiKey query\n  evidence: Send the key as a bearer token or append ?apiKey= to the URL.\n  location: query\n  how_to_obtain: Create a key on your account page . It's shown once.\ndocs: https://rows.page/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/rows-page/authentication/rows-page-authentication.yml
summary_line: 2 schemes
tags:
- Data
- Collaboration
- CSV
- JSON
- Parquet
---
