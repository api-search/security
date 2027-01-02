---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: inducive-ai-webreader-openapi.yml
  format: yaml
  label: WebReader API
  slug: webreader
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inducive-ai/openapi/inducive-ai-webreader-openapi.yml
- filename: inducive-ai-feedline-openapi.yml
  format: yaml
  label: Feedline API
  slug: feedline
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inducive-ai/openapi/inducive-ai-feedline-openapi.yml
- filename: inducive-ai-social-downloader-openapi.yml
  format: yaml
  label: Social Downloader API
  slug: social-downloader
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inducive-ai/openapi/inducive-ai-social-downloader-openapi.yml
- filename: inducive-ai-pipfeed-openapi.yml
  format: yaml
  label: PipFeed API
  slug: pipfeed
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inducive-ai/openapi/inducive-ai-pipfeed-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Inducive Authentication
name_suffix: Authentication
oauth_flows: []
overview: Inducive secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Inducive
provider_slug: inducive-ai
scheme_count: 1
schemes:
- description: Your api.market API key. Get one from the api.market dashboard under the product's plans.
  in: header
  name: apiMarketKey
  parameter: x-api-market-key
  sources:
  - openapi/inducive-ai-feedline-openapi.yml
  - openapi/inducive-ai-pipfeed-openapi.yml
  - openapi/inducive-ai-social-downloader-openapi.yml
  - openapi/inducive-ai-webreader-openapi.yml
  type: apiKey
slug: inducive-ai-authentication
source_filename: inducive-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/inducive-ai-feedline-openapi.yml, openapi/inducive-ai-pipfeed-openapi.yml, openapi/inducive-ai-social-downloader-openapi.yml,\n  openapi/inducive-ai-webreader-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiMarketKey\n  type: apiKey\n  in: header\n  parameter: x-api-market-key\n  description: Your api.market API key. Get one from the api.market dashboard under the product's\n    plans.\n  sources:\n  - openapi/inducive-ai-feedline-openapi.yml\n  - openapi/inducive-ai-pipfeed-openapi.yml\n  - openapi/inducive-ai-social-downloader-openapi.yml\n  - openapi/inducive-ai-webreader-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/inducive-ai/authentication/inducive-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Web Scraping
- Content Extraction
- Markdown
- RSS
- Social Media
- RAG
- AI Agents
---
