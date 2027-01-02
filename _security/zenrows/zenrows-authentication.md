---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: zenrows-universal-scraper-api-openapi.yml
  format: yaml
  label: ZenRows Universal Scraper API
  slug: zenrows-universal-scraper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-universal-scraper-api-openapi.yml
- filename: zenrows-account-api-openapi.yml
  format: yaml
  label: ZenRows Account API
  slug: zenrows-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-account-api-openapi.yml
- filename: zenrows-batch-api-openapi.yml
  format: yaml
  label: ZenRows Batch API
  slug: zenrows-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-batch-api-openapi.yml
- filename: zenrows-crawl-api-openapi.yml
  format: yaml
  label: ZenRows Crawl API
  slug: zenrows-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-crawl-api-openapi.yml
- filename: zenrows-extract-api-openapi.yml
  format: yaml
  label: ZenRows Extract API
  slug: zenrows-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-extract-api-openapi.yml
- filename: zenrows-fetch-api-openapi.yml
  format: yaml
  label: ZenRows Fetch API
  slug: zenrows-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-fetch-api-openapi.yml
- filename: zenrows-onboarding-api-openapi.yml
  format: yaml
  label: ZenRows Onboarding API
  slug: zenrows-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-onboarding-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ZenRows Authentication
name_suffix: Authentication
oauth_flows: []
overview: ZenRows secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ZenRows
provider_slug: zenrows
scheme_count: 1
schemes:
- description: ZenRows API key, passed as the `apikey` query parameter on every request.
  in: query
  name: ApiKeyAuth
  parameter: apikey
  sources:
  - openapi/zenrows-universal-scraper-openapi.yml
  type: apiKey
slug: zenrows-authentication
source_filename: zenrows-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/zenrows-universal-scraper-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - query\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: query\n  parameter: apikey\n  description: ZenRows API key, passed as the `apikey` query parameter on every request.\n  sources:\n  - openapi/zenrows-universal-scraper-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/zenrows/authentication/zenrows-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Web Scraping
- Data Extraction
- Anti-Bot
- Proxies
- Residential Proxies
- Browser Automation
- Screenshots
- CAPTCHA
- Artificial Intelligence
- MCP
- Spain
---
