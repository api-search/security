---
anonymous_access: false
api_key_in: []
api_specs:
- filename: crawlwise-site-audits-api-openapi.yml
  format: yaml
  label: Crawlwise Audits API
  slug: crawlwise-site-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-audits-api-openapi.yml
- filename: crawlwise-site-crawls-api-openapi.yml
  format: yaml
  label: Crawlwise Crawls API
  slug: crawlwise-site-crawls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-crawls-api-openapi.yml
- filename: crawlwise-site-credits-api-openapi.yml
  format: yaml
  label: Crawlwise Credits API
  slug: crawlwise-site-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-credits-api-openapi.yml
- filename: crawlwise-site-estimate-api-openapi.yml
  format: yaml
  label: Crawlwise Estimate API
  slug: crawlwise-site-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-estimate-api-openapi.yml
- filename: crawlwise-site-openapi-json-api-openapi.yml
  format: yaml
  label: Crawlwise Openapi.json API
  slug: crawlwise-site-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-openapi-json-api-openapi.yml
- filename: crawlwise-site-sites-api-openapi.yml
  format: yaml
  label: Crawlwise Sites API
  slug: crawlwise-site-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-sites-api-openapi.yml
- filename: crawlwise-site-tools-api-openapi.yml
  format: yaml
  label: Crawlwise Tools API
  slug: crawlwise-site-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlwise-site/openapi/crawlwise-site-tools-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Crawlwise Authentication
name_suffix: Authentication
oauth_flows: []
overview: Crawlwise secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Crawlwise
provider_slug: crawlwise-site
scheme_count: 2
schemes:
- bearerFormat: cw_live_…
  description: An API key from /account/api. Growth plan and above.
  docs_text: 'Authorization: Bearer cw_live_… Keys live at /account/api. Starter and the free plan cannot create keys; the API starts at Growth, $49.99/mo.'
  key_prefix: cw_live_
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/crawlwise-site-openapi.yml
  - https://crawlwise.site/docs/api
  type: http
- applies_to: MCP server https://crawlwise.site/mcp (not the REST API)
  description: The MCP server documents an OAuth sign-in (browser "Allow") as the preferred method, with a cw_live_ API key as the fallback. No scopes, authorization URL or token URL are published in the docs; the endpoint answers 401 anonymously (pre-flight probe).
  docs_text: Endpoint https://crawlwise.site/mcp · Growth and Agency. OAuth is preferred; a key from /account/api is the fallback.
  name: mcpOAuth
  sources:
  - https://crawlwise.site/agents
  - https://crawlwise.site/docs/mcp
  type: oauth2
slug: crawlwise-site-authentication
source_filename: crawlwise-site-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: searched\nsource: https://crawlwise.site/docs/api\ndocs: https://crawlwise.site/docs/api\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: cw_live_…\n  description: An API key from /account/api. Growth plan and above.\n  docs_text: \"Authorization: Bearer cw_live_… Keys live at /account/api. Starter and the free plan cannot create keys; the API starts at Growth, $49.99/mo.\"\n  key_prefix: cw_live_\n  sources:\n  - openapi/crawlwise-site-openapi.yml\n  - https://crawlwise.site/docs/api\n- name: mcpOAuth\n  type: oauth2\n  applies_to: MCP server https://crawlwise.site/mcp (not the REST API)\n  description: The MCP server documents an OAuth sign-in (browser \"Allow\") as the preferred method, with a cw_live_ API key as the fallback. No scopes, authorization URL or token URL are published in the docs; the endpoint answers 401 anonymously (pre-flight probe).\n  docs_text: \"\
  Endpoint https://crawlwise.site/mcp · Growth and Agency. OAuth is preferred; a key from /account/api is the fallback.\"\n  sources:\n  - https://crawlwise.site/agents\n  - https://crawlwise.site/docs/mcp\nnotes: API keys can carry scopes (error FORBIDDEN \"The key lacks the scope this path needs\"), but no scope list is published, so no scopes/ artifact was written.\n"
source_yaml_url: https://artifacts.apis.io/crawlwise-site/authentication/crawlwise-site-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- SEO
- SEO Audit
- AI Crawlers
- Web Crawling
- Site Monitoring
- MCP
- Developer Tools
---
