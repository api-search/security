---
anonymous_access: false
api_key_in: []
api_specs:
- filename: webanto-com-catalog-api-openapi.yml
  format: yaml
  label: Webanto Catalog API
  slug: webanto-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-catalog-api-openapi.yml
- filename: webanto-com-connected-products-api-openapi.yml
  format: yaml
  label: Webanto Connected products API
  slug: webanto-com-connected-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-connected-products-api-openapi.yml
- filename: webanto-com-gateway-api-openapi.yml
  format: yaml
  label: Webanto Gateway API
  slug: webanto-com-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-gateway-api-openapi.yml
- filename: webanto-com-inference-api-openapi.yml
  format: yaml
  label: Webanto Inference API
  slug: webanto-com-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-inference-api-openapi.yml
- filename: webanto-com-jobs-api-openapi.yml
  format: yaml
  label: Webanto Jobs API
  slug: webanto-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-jobs-api-openapi.yml
- filename: webanto-com-mcp-api-openapi.yml
  format: yaml
  label: Webanto MCP API
  slug: webanto-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-mcp-api-openapi.yml
- filename: webanto-com-operations-api-openapi.yml
  format: yaml
  label: Webanto Operations API
  slug: webanto-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-operations-api-openapi.yml
auth_types: []
description: Authentication schemes as published on the Webanto API documentation page.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Webanto Authentication
name_suffix: Authentication
oauth_flows: []
overview: Webanto declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Webanto
provider_slug: webanto-com
scheme_count: 1
schemes:
- evidence: Authenticate every request with a bearer API key in the Authorization header.
  header: Authorization
  how_to_obtain: Create and manage keys under Settings → API Keys; the raw key value is shown only once when you create or rotate a key.
  location: header
  name: Bearer
  type: http-bearer
slug: webanto-com-authentication
source_filename: webanto-com-authentication.yml
source_heading: Authentication Profile
source_url: https://webanto.com/docs/api
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://webanto.com/docs/api\nsources:\n- https://webanto.com/docs/api\ndescription: Authentication schemes as published on the Webanto API documentation page.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Authenticate every request with a bearer API key in the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create and manage keys under Settings → API Keys; the raw key value is shown only once when you create or rotate a key.\nnote: No OAuth2 flows or other authentication schemes are documented on the page.\ndocs: https://webanto.com/docs/api\n"
source_yaml_url: https://artifacts.apis.io/webanto-com/authentication/webanto-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- E-Commerce
- Content Generation
- Developer API
- Software-as-a-Service
---
