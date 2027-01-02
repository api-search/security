---
anonymous_access: false
api_key_in: []
api_specs:
- filename: productdatamcp-com-aliexpress-api-openapi.yml
  format: yaml
  label: Product Data MCP Aliexpress API
  slug: productdatamcp-com-aliexpress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-aliexpress-api-openapi.yml
- filename: productdatamcp-com-amazon-api-openapi.yml
  format: yaml
  label: Product Data MCP Amazon API
  slug: productdatamcp-com-amazon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-amazon-api-openapi.yml
- filename: productdatamcp-com-etsy-api-openapi.yml
  format: yaml
  label: Product Data MCP Etsy API
  slug: productdatamcp-com-etsy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-etsy-api-openapi.yml
- filename: productdatamcp-com-feedback-api-openapi.yml
  format: yaml
  label: Product Data MCP Feedback API
  slug: productdatamcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-feedback-api-openapi.yml
- filename: productdatamcp-com-games-api-openapi.yml
  format: yaml
  label: Product Data MCP Games API
  slug: productdatamcp-com-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-games-api-openapi.yml
- filename: productdatamcp-com-gumtree-api-openapi.yml
  format: yaml
  label: Product Data MCP Gumtree API
  slug: productdatamcp-com-gumtree-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-gumtree-api-openapi.yml
- filename: productdatamcp-com-hm-api-openapi.yml
  format: yaml
  label: Product Data MCP Hm API
  slug: productdatamcp-com-hm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-hm-api-openapi.yml
- filename: productdatamcp-com-klarna-api-openapi.yml
  format: yaml
  label: Product Data MCP Klarna API
  slug: productdatamcp-com-klarna-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-klarna-api-openapi.yml
- filename: productdatamcp-com-products-api-openapi.yml
  format: yaml
  label: Product Data MCP Products API
  slug: productdatamcp-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-products-api-openapi.yml
- filename: productdatamcp-com-recalls-api-openapi.yml
  format: yaml
  label: Product Data MCP Recalls API
  slug: productdatamcp-com-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-recalls-api-openapi.yml
- filename: productdatamcp-com-sephora-api-openapi.yml
  format: yaml
  label: Product Data MCP Sephora API
  slug: productdatamcp-com-sephora-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-sephora-api-openapi.yml
- filename: productdatamcp-com-target-api-openapi.yml
  format: yaml
  label: Product Data MCP Target API
  slug: productdatamcp-com-target-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-target-api-openapi.yml
- filename: productdatamcp-com-walmart-api-openapi.yml
  format: yaml
  label: Product Data MCP Walmart API
  slug: productdatamcp-com-walmart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-walmart-api-openapi.yml
auth_types: []
description: Authentication uses a Bearer token passed in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Product Data MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Product Data MCP declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Product Data MCP
provider_slug: productdatamcp-com
scheme_count: 1
schemes:
- evidence: Get an API key (keys start with `pdm_`).
  header: Authorization
  how_to_obtain: POST https://productdatamcp.com/agent/start with JSON body {"client":"<your name>"} to receive a device_code, then poll POST https://productdatamcp.com/agent/token with the device_code until status is approved and a key (starting with pdm_) is returned.
  location: header
  name: Bearer
  type: http-bearer
slug: productdatamcp-com-authentication
source_filename: productdatamcp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://productdatamcp.com/connect.md
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://productdatamcp.com/connect.md\nsources:\n- https://productdatamcp.com/connect.md\n- https://productdatamcp.com/agent-setup.md\ndescription: Authentication uses a Bearer token passed in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Get an API key (keys start with `pdm_`).\n  location: header\n  header: Authorization\n  how_to_obtain: POST https://productdatamcp.com/agent/start with JSON body {\"client\":\"<your name>\"} to receive a device_code, then poll POST\n    https://productdatamcp.com/agent/token with the device_code until status is approved and a key (starting with pdm_) is returned.\nnote: 'All examples show the header format \"Authorization: Bearer YOUR_KEY\".'\ndocs: https://productdatamcp.com/connect.md\n"
source_yaml_url: https://artifacts.apis.io/productdatamcp-com/authentication/productdatamcp-com-authentication.yml
summary_line: 1 scheme
tags:
- Product Data
- AI Agents
- Price Comparison
- Reviews
---
