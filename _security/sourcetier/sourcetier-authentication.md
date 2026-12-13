---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: sourcetier-agents-api-openapi.yml
  format: yaml
  label: SourceTier Agents API
  slug: sourcetier-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-agents-api-openapi.yml
- filename: sourcetier-alternatives-api-openapi.yml
  format: yaml
  label: SourceTier Alternatives API
  slug: sourcetier-alternatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-alternatives-api-openapi.yml
- filename: sourcetier-ask-api-openapi.yml
  format: yaml
  label: SourceTier Ask API
  slug: sourcetier-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-ask-api-openapi.yml
- filename: sourcetier-attributes-api-openapi.yml
  format: yaml
  label: SourceTier Attributes API
  slug: sourcetier-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-attributes-api-openapi.yml
- filename: sourcetier-categories-api-openapi.yml
  format: yaml
  label: SourceTier Categories API
  slug: sourcetier-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-categories-api-openapi.yml
- filename: sourcetier-changes-api-openapi.yml
  format: yaml
  label: SourceTier Changes API
  slug: sourcetier-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-changes-api-openapi.yml
- filename: sourcetier-compare-api-openapi.yml
  format: yaml
  label: SourceTier Compare API
  slug: sourcetier-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-compare-api-openapi.yml
- filename: sourcetier-export-api-openapi.yml
  format: yaml
  label: SourceTier Export API
  slug: sourcetier-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-export-api-openapi.yml
- filename: sourcetier-finder-api-openapi.yml
  format: yaml
  label: SourceTier Finder API
  slug: sourcetier-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-finder-api-openapi.yml
- filename: sourcetier-integrations-api-openapi.yml
  format: yaml
  label: SourceTier Integrations API
  slug: sourcetier-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-integrations-api-openapi.yml
- filename: sourcetier-methodology-api-openapi.yml
  format: yaml
  label: SourceTier Methodology API
  slug: sourcetier-methodology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-methodology-api-openapi.yml
- filename: sourcetier-organizations-api-openapi.yml
  format: yaml
  label: SourceTier Organizations API
  slug: sourcetier-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-organizations-api-openapi.yml
- filename: sourcetier-products-api-openapi.yml
  format: yaml
  label: SourceTier Products API
  slug: sourcetier-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-products-api-openapi.yml
- filename: sourcetier-products-csv-api-openapi.yml
  format: yaml
  label: SourceTier Products.csv API
  slug: sourcetier-products-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-products-csv-api-openapi.yml
- filename: sourcetier-search-api-openapi.yml
  format: yaml
  label: SourceTier Search API
  slug: sourcetier-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-search-api-openapi.yml
- filename: sourcetier-sourcetier-api-api-openapi.yml
  format: yaml
  label: SourceTier SourceTier API
  slug: sourcetier-sourcetier-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-sourcetier-api-api-openapi.yml
- filename: sourcetier-statements-api-openapi.yml
  format: yaml
  label: SourceTier Statements API
  slug: sourcetier-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-statements-api-openapi.yml
- filename: sourcetier-vendors-api-openapi.yml
  format: yaml
  label: SourceTier Vendors API
  slug: sourcetier-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-vendors-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SourceTier Authentication
name_suffix: Authentication
oauth_flows: []
overview: SourceTier secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SourceTier
provider_slug: sourcetier
scheme_count: 1
schemes:
- description: 'Optional for every endpoint except the exports. Tiers: open (1000 requests per day); licensed (50000 requests per day); bulk (200000 requests per day, bulk export). Without a key the open tier applies. See /data-licensing.'
  in: header
  name: ApiKey
  parameter: X-API-Key
  sources:
  - openapi/sourcetier-openapi.json
  type: apiKey
slug: sourcetier-authentication
source_filename: sourcetier-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/sourcetier-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'Optional for every endpoint except the exports. Tiers: open (1000 requests per\n    day); licensed (50000 requests per day); bulk (200000 requests per day, bulk export). Without\n    a key the open tier applies. See /data-licensing.'\n  sources:\n  - openapi/sourcetier-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sourcetier/authentication/sourcetier-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Software
- Comparison
- Data
---
