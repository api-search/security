---
anonymous_access: false
api_key_in: []
api_specs:
- filename: webscrapermcp-com-feedback-api-openapi.yml
  format: yaml
  label: Web Scraper MCP Feedback API
  slug: webscrapermcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webscrapermcp-com/openapi/webscrapermcp-com-feedback-api-openapi.yml
- filename: webscrapermcp-com-web-api-openapi.yml
  format: yaml
  label: Web Scraper MCP Web API
  slug: webscrapermcp-com-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webscrapermcp-com/openapi/webscrapermcp-com-web-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Web Scraper MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Web Scraper MCP secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Web Scraper MCP
provider_slug: webscrapermcp-com
scheme_count: 1
schemes:
- description: 'Get your free API key: https://webscrapermcp.com/login. Send it as `Authorization: Bearer <key>`.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/webscrapermcp-com-openapi.json
  type: http
slug: webscrapermcp-com-authentication
source_filename: webscrapermcp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/webscrapermcp-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Get your free API key: https://webscrapermcp.com/login. Send it as `Authorization:\n    Bearer <key>`.'\n  sources:\n  - openapi/webscrapermcp-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/webscrapermcp-com/authentication/webscrapermcp-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Web Scraping
- MCP
- Artificial Intelligence
---
