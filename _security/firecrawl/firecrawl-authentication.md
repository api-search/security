---
anonymous_access: false
api_key_in: []
api_specs:
- filename: firecrawl-account-api-openapi.yml
  format: yaml
  label: Firecrawl Account API
  slug: firecrawl-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-account-api-openapi.yml
- filename: firecrawl-agent-api-openapi.yml
  format: yaml
  label: Firecrawl Agent API
  slug: firecrawl-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-agent-api-openapi.yml
- filename: firecrawl-billing-api-openapi.yml
  format: yaml
  label: Firecrawl Billing API
  slug: firecrawl-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-billing-api-openapi.yml
- filename: firecrawl-browser-api-openapi.yml
  format: yaml
  label: Firecrawl Browser API
  slug: firecrawl-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-browser-api-openapi.yml
- filename: firecrawl-crawling-api-openapi.yml
  format: yaml
  label: Firecrawl Crawling API
  slug: firecrawl-crawling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-crawling-api-openapi.yml
- filename: firecrawl-extraction-api-openapi.yml
  format: yaml
  label: Firecrawl Extraction API
  slug: firecrawl-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-extraction-api-openapi.yml
- filename: firecrawl-mapping-api-openapi.yml
  format: yaml
  label: Firecrawl Mapping API
  slug: firecrawl-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-mapping-api-openapi.yml
- filename: firecrawl-miscellaneous-api-openapi.yml
  format: yaml
  label: Firecrawl Miscellaneous API
  slug: firecrawl-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-miscellaneous-api-openapi.yml
- filename: firecrawl-scraping-api-openapi.yml
  format: yaml
  label: Firecrawl Scraping API
  slug: firecrawl-scraping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-scraping-api-openapi.yml
- filename: firecrawl-search-api-openapi.yml
  format: yaml
  label: Firecrawl Search API
  slug: firecrawl-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-search-api-openapi.yml
- filename: firecrawl-developer-api-openapi.yml
  format: yaml
  label: Firecrawl Developer API
  slug: firecrawl-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-developer-api-openapi.yml
- filename: firecrawl-feedback-api-openapi.yml
  format: yaml
  label: Firecrawl Feedback API
  slug: firecrawl-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-feedback-api-openapi.yml
- filename: firecrawl-government-api-openapi.yml
  format: yaml
  label: Firecrawl Government API
  slug: firecrawl-government-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-government-api-openapi.yml
- filename: firecrawl-interact-api-openapi.yml
  format: yaml
  label: Firecrawl Interact API
  slug: firecrawl-interact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-interact-api-openapi.yml
- filename: firecrawl-llms-txt-api-openapi.yml
  format: yaml
  label: Firecrawl LLMs.txt API
  slug: firecrawl-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-llms-txt-api-openapi.yml
- filename: firecrawl-monitoring-api-openapi.yml
  format: yaml
  label: Firecrawl Monitoring API
  slug: firecrawl-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-monitoring-api-openapi.yml
- filename: firecrawl-research-api-openapi.yml
  format: yaml
  label: Firecrawl Research API
  slug: firecrawl-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-research-api-openapi.yml
- filename: firecrawl-support-api-openapi.yml
  format: yaml
  label: Firecrawl Support API
  slug: firecrawl-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-support-api-openapi.yml
- filename: firecrawl-threat-protection-api-openapi.yml
  format: yaml
  label: Firecrawl Threat Protection API
  slug: firecrawl-threat-protection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-threat-protection-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Firecrawl Authentication
name_suffix: Authentication
oauth_flows: []
overview: Firecrawl secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Firecrawl
provider_slug: firecrawl
scheme_count: 1
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/firecrawl-openapi-original.json
  type: http
slug: firecrawl-authentication
source_filename: firecrawl-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/firecrawl-openapi-original.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/firecrawl-openapi-original.json\n"
source_yaml_url: https://artifacts.apis.io/firecrawl/authentication/firecrawl-authentication.yml
summary_line: http · 1 scheme
tags:
- Crawling
- Data Extraction
- Web Scraping
- URLs
- Artificial Intelligence
- Markdown
---
