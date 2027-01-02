---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: domscout-io-account-api-openapi.yml
  format: yaml
  label: domscout Account API
  slug: domscout-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-account-api-openapi.yml
- filename: domscout-io-ai-api-openapi.yml
  format: yaml
  label: domscout AI API
  slug: domscout-io-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-ai-api-openapi.yml
- filename: domscout-io-batch-api-openapi.yml
  format: yaml
  label: domscout Batch API
  slug: domscout-io-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-batch-api-openapi.yml
- filename: domscout-io-capture-api-openapi.yml
  format: yaml
  label: domscout Capture API
  slug: domscout-io-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-capture-api-openapi.yml
- filename: domscout-io-crawl-api-openapi.yml
  format: yaml
  label: domscout Crawl API
  slug: domscout-io-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-crawl-api-openapi.yml
- filename: domscout-io-crawl-schedules-api-openapi.yml
  format: yaml
  label: domscout Crawl schedules API
  slug: domscout-io-crawl-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-crawl-schedules-api-openapi.yml
- filename: domscout-io-discovery-api-openapi.yml
  format: yaml
  label: domscout Discovery API
  slug: domscout-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-discovery-api-openapi.yml
- filename: domscout-io-feedback-api-openapi.yml
  format: yaml
  label: domscout Feedback API
  slug: domscout-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-feedback-api-openapi.yml
- filename: domscout-io-jobs-api-openapi.yml
  format: yaml
  label: domscout Jobs API
  slug: domscout-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-jobs-api-openapi.yml
- filename: domscout-io-monitors-api-openapi.yml
  format: yaml
  label: domscout Monitors API
  slug: domscout-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-monitors-api-openapi.yml
- filename: domscout-io-search-api-openapi.yml
  format: yaml
  label: domscout Search API
  slug: domscout-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-search-api-openapi.yml
- filename: domscout-io-semantic-index-api-openapi.yml
  format: yaml
  label: domscout Semantic Index API
  slug: domscout-io-semantic-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-semantic-index-api-openapi.yml
- filename: domscout-io-webhooks-api-openapi.yml
  format: yaml
  label: domscout Webhooks API
  slug: domscout-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: domscout Authentication
name_suffix: Authentication
oauth_flows: []
overview: domscout secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: domscout
provider_slug: domscout-io
scheme_count: 1
schemes:
- description: A valid domscout API key. A request without one is refused with 403 API_KEY_REQUIRED, whose details link to key creation and to an anonymous, rate-limited demo capture at https://www.domscout.io/api/playground/demo.
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/domscout-io-openapi.yml
  type: apiKey
slug: domscout-io-authentication
source_filename: domscout-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: openapi/domscout-io-openapi.yml ; https://www.domscout.io/llms-full.txt ; https://www.domscout.io/docs/mcp\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: A valid domscout API key. A request without one is refused with 403 API_KEY_REQUIRED, whose details link to\n    key creation and to an anonymous, rate-limited demo capture at https://www.domscout.io/api/playground/demo.\n  sources:\n  - openapi/domscout-io-openapi.yml\ndocs: https://www.domscout.io/llms-full.txt\nkey_management:\n  dashboard: https://www.domscout.io/dashboard/api-keys\n  storage: Keys are stored only as SHA-256 hashes, with a short non-secret prefix to tell them apart.\n  rotation: Rotating it from the dashboard invalidates the old key immediately, and revoking it stops it at once.\n  prefix_example: ds_\nmcp_auth:\n  endpoint: https://www.domscout.io/mcp\n\
  \  methods:\n  - oauth\n  - bearer api key\n  authorization_server: https://clerk.domscout.io\n  protected_resource_metadata: https://www.domscout.io/.well-known/oauth-protected-resource\nsigned_urls:\n  operation: getSignedScreenshot\n  scheme: HMAC-SHA256 query signature keyed with the account URL signing secret\n  docs: https://www.domscout.io/docs/signed-urls\n"
source_yaml_url: https://artifacts.apis.io/domscout-io/authentication/domscout-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Browser Automation
- Screenshots
- Web Scraping
- Markdown
- Crawling
- AI Agents
- MCP
- Web Monitoring
- Headless Chrome
---
