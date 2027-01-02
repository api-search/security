---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bitfetcher-io-scrapify-api-api-openapi.yml
  format: yaml
  label: BitFetcher Scrapify API
  slug: bitfetcher-io-scrapify-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitfetcher-io/openapi/bitfetcher-io-scrapify-api-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: BitFetcher Authentication
name_suffix: Authentication
oauth_flows: []
overview: BitFetcher declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: BitFetcher
provider_slug: bitfetcher-io
scheme_count: 2
schemes:
- applies_to:
  - Scraping API https://api.bitfetcher.io/v1/
  - Cloud Browser API /v1/browsers
  description: 'api_key required: Your unique API key for authentication.'
  evidence: curl -G "https://api.bitfetcher.io/v1/" -d api_key=YOUR_API_KEY
  in: query
  name: api_key (query)
  parameter: api_key
  type: apiKey
- applies_to:
  - MCP server https://mcp.bitfetcher.io/mcp
  description: 'The key goes in an Authorization: Bearer header, never in the URL.'
  env: BITFETCHER_API_KEY
  name: Bearer API key (MCP)
  probe:
    date: '2026-12-24'
    status: 401
    www_authenticate: Bearer realm="bitfetcher"
  scheme: bearer
  type: http
slug: bitfetcher-io-authentication
source_filename: bitfetcher-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.bitfetcher.io/api-overview.html\n- https://docs.bitfetcher.io/browser/api.html\n- https://docs.bitfetcher.io/mcp/\ndocs: https://docs.bitfetcher.io/api-overview.html\nschemes:\n- name: api_key (query)\n  type: apiKey\n  in: query\n  parameter: api_key\n  applies_to:\n  - Scraping API https://api.bitfetcher.io/v1/\n  - Cloud Browser API /v1/browsers\n  description: 'api_key required: Your unique API key for authentication.'\n  evidence: curl -G \"https://api.bitfetcher.io/v1/\" -d api_key=YOUR_API_KEY\n- name: Bearer API key (MCP)\n  type: http\n  scheme: bearer\n  applies_to:\n  - MCP server https://mcp.bitfetcher.io/mcp\n  description: 'The key goes in an Authorization: Bearer header, never in the URL.'\n  env: BITFETCHER_API_KEY\n  probe:\n    status: 401\n    www_authenticate: Bearer realm=\"bitfetcher\"\n    date: '2026-12-24'\nkey_issuance: Sign up, copy your API key from the dashboard (https://bitfetcher.io/register).\n\
  oauth: false\nnote: The published OpenAPI declares no securitySchemes; the overlay overlays/bitfetcher-io-openapi-overlay.yaml\n  adds the documented api_key query scheme.\n"
source_yaml_url: https://artifacts.apis.io/bitfetcher-io/authentication/bitfetcher-io-authentication.yml
summary_line: 2 schemes
tags:
- Web Scraping
- Browser Automation
- Proxies
- Data Extraction
- MCP
- Company
---
