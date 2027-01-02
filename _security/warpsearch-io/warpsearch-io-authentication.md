---
anonymous_access: false
api_key_in: []
api_specs:
- filename: warpsearch-io-auth-api-openapi.yml
  format: yaml
  label: WarpSearch Auth API
  slug: warpsearch-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-auth-api-openapi.yml
- filename: warpsearch-io-collections-api-openapi.yml
  format: yaml
  label: WarpSearch Collections API
  slug: warpsearch-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-collections-api-openapi.yml
- filename: warpsearch-io-compat-api-openapi.yml
  format: yaml
  label: WarpSearch Compat API
  slug: warpsearch-io-compat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-compat-api-openapi.yml
- filename: warpsearch-io-count-api-openapi.yml
  format: yaml
  label: WarpSearch Count API
  slug: warpsearch-io-count-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-count-api-openapi.yml
- filename: warpsearch-io-graph-api-openapi.yml
  format: yaml
  label: WarpSearch Graph API
  slug: warpsearch-io-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-graph-api-openapi.yml
- filename: warpsearch-io-match-api-openapi.yml
  format: yaml
  label: WarpSearch Match API
  slug: warpsearch-io-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-match-api-openapi.yml
- filename: warpsearch-io-mcp-api-openapi.yml
  format: yaml
  label: WarpSearch MCP API
  slug: warpsearch-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-mcp-api-openapi.yml
- filename: warpsearch-io-openapi-yaml-api-openapi.yml
  format: yaml
  label: WarpSearch Openapi.yaml API
  slug: warpsearch-io-openapi-yaml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-openapi-yaml-api-openapi.yml
- filename: warpsearch-io-search-api-openapi.yml
  format: yaml
  label: WarpSearch Search API
  slug: warpsearch-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-search-api-openapi.yml
- filename: warpsearch-io-usage-api-openapi.yml
  format: yaml
  label: WarpSearch Usage API
  slug: warpsearch-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-usage-api-openapi.yml
- filename: warpsearch-io-warpsearch-gateway-search-api-api-openapi.yml
  format: yaml
  label: WarpSearch WarpSearch Gateway Search API
  slug: warpsearch-io-warpsearch-gateway-search-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpsearch-io/openapi/warpsearch-io-warpsearch-gateway-search-api-api-openapi.yml
auth_types: []
description: Authentication methods for WarpSearch
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: WarpSearch Authentication
name_suffix: Authentication
oauth_flows: []
overview: WarpSearch declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: WarpSearch
provider_slug: warpsearch-io
scheme_count: 3
schemes:
- evidence: 'Send the key as a bearer token: curl https://api.warpsearch.io/v1/collections -H "Authorization: Bearer $WARPSEARCH_API_KEY"'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
- evidence: 'the key is also accepted as `X-API-Key: <key>`'
  header: X-API-Key
  location: header
  name: X-API-Key
  type: apiKey
- evidence: the password of HTTP Basic with username `apikey` or an empty username
  header: Authorization
  location: header
  name: Basic
  type: http-basic
slug: warpsearch-io-authentication
source_filename: warpsearch-io-authentication.yml
source_heading: Authentication Profile
source_url: https://warpsearch.io/docs/access-control.md
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://warpsearch.io/docs/access-control.md\nsources:\n- https://warpsearch.io/docs/access-control.md\n- https://warpsearch.io/docs/access-control\n- https://warpsearch.io/docs/quickstart.md\n- https://warpsearch.io/docs/agent-quickstart.md\ndescription: Authentication methods for WarpSearch\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send the key as a bearer token: curl https://api.warpsearch.io/v1/collections -H \"Authorization: Bearer $WARPSEARCH_API_KEY\"'\n  location: header\n  header: Authorization\n- type: apiKey\n  name: X-API-Key\n  evidence: 'the key is also accepted as `X-API-Key: <key>`'\n  location: header\n  header: X-API-Key\n- type: http-basic\n  name: Basic\n  evidence: the password of HTTP Basic with username `apikey` or an empty username\n  location: header\n  header: Authorization\nnote: No OAuth2 flows are documented for WarpSearch. 1 extracted\
  \ row(s) were dropped because their quote was not on the page.\ndocs: https://warpsearch.io/docs/access-control.md\n"
source_yaml_url: https://artifacts.apis.io/warpsearch-io/authentication/warpsearch-io-authentication.yml
summary_line: 3 schemes
tags:
- Search
- Artificial Intelligence
- Serverless
- Vectors
- Keyword
---
