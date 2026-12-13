---
anonymous_access: false
api_key_in: []
api_specs:
- filename: searcherries-com-openapi-generated.yml
  format: yaml
  label: Searcherries API
  slug: searcherries-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searcherries-com/openapi/_ae-authored/searcherries-com-openapi-generated.yml
auth_types: []
description: Searcherries supports authentication via personal access tokens used as Bearer tokens in the Authorization header. OAuth is mentioned but no token or authorize URLs, flows, or scopes are documented.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Searcherries Authentication
name_suffix: Authentication
oauth_flows: []
overview: Searcherries declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Searcherries
provider_slug: searcherries-com
scheme_count: 1
schemes:
- evidence: If the app only supports a bearer token, create one as described below and set the Authorization header to Bearer YOUR_TOKEN.
  header: Authorization
  how_to_obtain: Create a token in the Searcherries MCP UI under the Access tokens tab; copy the displayed value.
  location: header
  name: Personal Access Token
  type: http-bearer
slug: searcherries-com-authentication
source_filename: searcherries-com-authentication.yml
source_heading: Authentication Profile
source_url: https://searcherries.com/docs/mcp/access-tokens
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://searcherries.com/docs/mcp/access-tokens\nsources:\n- https://searcherries.com/docs/mcp/access-tokens\n- https://searcherries.com/docs/getting-started/quick-start\n- https://searcherries.com/docs/getting-started/account\n- https://searcherries.com/docs/getting-started/first-report\ndescription: Searcherries supports authentication via personal access tokens used as Bearer tokens in the Authorization header. OAuth is mentioned\n  but no token or authorize URLs, flows, or scopes are documented.\nschemes:\n- type: http-bearer\n  name: Personal Access Token\n  evidence: If the app only supports a bearer token, create one as described below and set the Authorization header to Bearer YOUR_TOKEN.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a token in the Searcherries MCP UI under the Access tokens tab; copy the displayed value.\nnote: OAuth flows are referenced\
  \ but no concrete URLs, scopes, or flow details are provided on the pages.\ndocs: https://searcherries.com/docs/mcp/access-tokens\n"
source_yaml_url: https://artifacts.apis.io/searcherries-com/authentication/searcherries-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- SEO
- Marketing
- Software-as-a-Service
- Small Business
---
