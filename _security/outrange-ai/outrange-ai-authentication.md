---
anonymous_access: false
api_key_in: []
api_specs:
- filename: outrange-ai-crawl-api-openapi.yml
  format: yaml
  label: Outrange Crawl API
  slug: outrange-ai-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outrange-ai/openapi/outrange-ai-crawl-api-openapi.yml
- filename: outrange-ai-estimate-api-openapi.yml
  format: yaml
  label: Outrange Estimate API
  slug: outrange-ai-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outrange-ai/openapi/outrange-ai-estimate-api-openapi.yml
- filename: outrange-ai-map-api-openapi.yml
  format: yaml
  label: Outrange Map API
  slug: outrange-ai-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outrange-ai/openapi/outrange-ai-map-api-openapi.yml
- filename: outrange-ai-scrape-api-openapi.yml
  format: yaml
  label: Outrange Scrape API
  slug: outrange-ai-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outrange-ai/openapi/outrange-ai-scrape-api-openapi.yml
- filename: outrange-ai-search-api-openapi.yml
  format: yaml
  label: Outrange Search API
  slug: outrange-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outrange-ai/openapi/outrange-ai-search-api-openapi.yml
- filename: outrange-ai-usage-api-openapi.yml
  format: yaml
  label: Outrange Usage API
  slug: outrange-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outrange-ai/openapi/outrange-ai-usage-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Outrange Authentication
name_suffix: Authentication
oauth_flows: []
overview: Outrange secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Outrange
provider_slug: outrange-ai
scheme_count: 1
schemes:
- description: API key, starts with pt_live_.
  env_var: OUTRANGE_API_KEY
  format: Bearer <API key>
  header: Authorization
  key_management: Create, name and revoke keys in the dashboard (https://outrange.ai/app/keys); revocation takes effect at once.
  key_prefix: pt_live_
  name: bearerAuth
  per_key_limits: Each key can carry a monthly spend limit.
  scheme: bearer
  sources:
  - openapi/outrange-ai-openapi.yml
  - https://outrange.ai/docs/authentication
  type: http
slug: outrange-ai-authentication
source_filename: outrange-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://outrange.ai/docs/authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key, starts with pt_live_.\n  sources:\n  - openapi/outrange-ai-openapi.yml\n  - https://outrange.ai/docs/authentication\n  header: Authorization\n  format: Bearer <API key>\n  key_prefix: pt_live_\n  key_management: Create, name and revoke keys in the dashboard (https://outrange.ai/app/keys); revocation takes effect at\n    once.\n  env_var: OUTRANGE_API_KEY\n  per_key_limits: Each key can carry a monthly spend limit.\ndocs: https://outrange.ai/docs/authentication\nerrors:\n- status: 401\n  code: unauthorized\n  when: The key is missing, malformed or revoked.\nalternative_payment: Privacy policy and terms mention access paid with x402 (PayAI facilitator on Base); the API docs do not\n  document an x402 flow.\n"
source_yaml_url: https://artifacts.apis.io/outrange-ai/authentication/outrange-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Web Scraping
- Search
- SERP
- Crawling
- AI Agents
- Markdown
- Data Extraction
---
