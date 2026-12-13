---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: shapesoda-com-account-api-openapi.yml
  format: yaml
  label: Shapesoda Account API
  slug: shapesoda-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapesoda-com/openapi/shapesoda-com-account-api-openapi.yml
- filename: shapesoda-com-mcp-api-openapi.yml
  format: yaml
  label: Shapesoda MCP API
  slug: shapesoda-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapesoda-com/openapi/shapesoda-com-mcp-api-openapi.yml
- filename: shapesoda-com-plans-api-openapi.yml
  format: yaml
  label: Shapesoda Plans API
  slug: shapesoda-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapesoda-com/openapi/shapesoda-com-plans-api-openapi.yml
- filename: shapesoda-com-results-api-openapi.yml
  format: yaml
  label: Shapesoda Results API
  slug: shapesoda-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapesoda-com/openapi/shapesoda-com-results-api-openapi.yml
- filename: shapesoda-com-vectorize-api-openapi.yml
  format: yaml
  label: Shapesoda Vectorize API
  slug: shapesoda-com-vectorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapesoda-com/openapi/shapesoda-com-vectorize-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Shapesoda Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shapesoda secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Shapesoda
provider_slug: shapesoda-com
scheme_count: 2
schemes:
- description: 'API key from the account menu on shapesoda.com, e.g. `Authorization: Bearer ssk_…`.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/shapesoda-com-openapi.json
  type: http
- description: 'Result token in the query string: `?token=<result_token>`. Prefer the Authorization header: a token in a URL can leak into access logs, browser history and analytics. Links returned by MCP already carry it.'
  in: query
  name: resultTokenQuery
  parameter: token
  sources:
  - openapi/shapesoda-com-openapi.json
  type: apiKey
slug: shapesoda-com-authentication
source_filename: shapesoda-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/shapesoda-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - query\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key from the account menu on shapesoda.com, e.g. `Authorization: Bearer\n    ssk_…`.'\n  sources:\n  - openapi/shapesoda-com-openapi.json\n- name: resultTokenQuery\n  type: apiKey\n  in: query\n  parameter: token\n  description: 'Result token in the query string: `?token=<result_token>`. Prefer the Authorization\n    header: a token in a URL can leak into access logs, browser history and analytics. Links\n    returned by MCP already carry it.'\n  sources:\n  - openapi/shapesoda-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/shapesoda-com/authentication/shapesoda-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Image Conversion
- Vector Graphics
- Software-as-a-Service
---
