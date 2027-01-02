---
anonymous_access: false
api_key_in: []
api_specs:
- filename: spider-cloud-links-api-openapi.yml
  format: yaml
  label: Spider Links API
  slug: spider-cloud-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-links-api-openapi.yml
- filename: spider-cloud-scraping-api-openapi.yml
  format: yaml
  label: Spider Scraping API
  slug: spider-cloud-scraping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-scraping-api-openapi.yml
- filename: spider-cloud-screenshot-api-openapi.yml
  format: yaml
  label: Spider Screenshot API
  slug: spider-cloud-screenshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-screenshot-api-openapi.yml
- filename: spider-cloud-search-api-openapi.yml
  format: yaml
  label: Spider Search API
  slug: spider-cloud-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-search-api-openapi.yml
- filename: spider-cloud-transform-api-openapi.yml
  format: yaml
  label: Spider Transform API
  slug: spider-cloud-transform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-transform-api-openapi.yml
- filename: spider-cloud-unblocker-api-openapi.yml
  format: yaml
  label: Spider Unblocker API
  slug: spider-cloud-unblocker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-unblocker-api-openapi.yml
- filename: spider-cloud-account-api-openapi.yml
  format: yaml
  label: Spider Account API
  slug: spider-cloud-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-account-api-openapi.yml
- filename: spider-cloud-ai-api-openapi.yml
  format: yaml
  label: Spider AI API
  slug: spider-cloud-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-ai-api-openapi.yml
- filename: spider-cloud-core-api-openapi.yml
  format: yaml
  label: Spider Core API
  slug: spider-cloud-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-core-api-openapi.yml
- filename: spider-cloud-crawling-api-openapi.yml
  format: yaml
  label: Spider Crawling API
  slug: spider-cloud-crawling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-crawling-api-openapi.yml
- filename: spider-cloud-data-api-openapi.yml
  format: yaml
  label: Spider Data API
  slug: spider-cloud-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-data-api-openapi.yml
- filename: spider-cloud-fetch-api-openapi.yml
  format: yaml
  label: Spider Fetch API
  slug: spider-cloud-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-fetch-api-openapi.yml
- filename: spider-cloud-unlimited-api-openapi.yml
  format: yaml
  label: Spider Unlimited API
  slug: spider-cloud-unlimited-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-unlimited-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Spider Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spider secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Spider
provider_slug: spider-cloud
scheme_count: 1
schemes:
- bearerFormat: API Key
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/spider-cloud-openapi.yml
  type: http
slug: spider-cloud-authentication
source_filename: spider-cloud-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/spider-cloud-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  sources:\n  - openapi/spider-cloud-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/spider-cloud/authentication/spider-cloud-authentication.yml
summary_line: http · 1 scheme
tags:
- Crawling
- Web Scraping
- Data Extraction
- URLs
- Artificial Intelligence
- Markdown
- MCP
- Rust
- Browser Automation
- Proxies
---
