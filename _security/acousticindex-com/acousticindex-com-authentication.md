---
anonymous_access: false
api_key_in: []
api_specs:
- filename: acousticindex-com-materials-api-openapi.yml
  format: yaml
  label: Acoustic Index Materials API
  slug: acousticindex-com-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acousticindex-com/openapi/acousticindex-com-materials-api-openapi.yml
auth_types:
- http-bearer
description: Authentication uses an opaque API key sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Acoustic Index Authentication
name_suffix: Authentication
oauth_flows: []
overview: Acoustic Index secures its APIs with http-bearer across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Acoustic Index
provider_slug: acousticindex-com
scheme_count: 1
schemes:
- evidence: Send your API key in the Authorization header on every request.
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
slug: acousticindex-com-authentication
source_filename: acousticindex-com-authentication.yml
source_heading: Authentication Profile
source_url: https://acousticindex.com/api/reference#tag/materials/GET/public/search
source_yaml: "generated: '2026-12-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://acousticindex.com/api/reference#tag/materials/GET/public/search\nsources:\n- https://acousticindex.com/api/reference#tag/materials/GET/public/search\n- https://acousticindex.com/api/reference#tag/materials/GET/public/compare-products\n- https://acousticindex.com/api/reference\n- https://acousticindex.com/api/authentication\ndescription: Authentication uses an opaque API key sent as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Send your API key in the Authorization header on every request.\n  location: header\n  header: Authorization\nnote: No OAuth2 flows are described; authentication is a simple API key in the Authorization header.\ndocs: https://acousticindex.com/api/reference#tag/materials/GET/public/search\n"
source_yaml_url: https://artifacts.apis.io/acousticindex-com/authentication/acousticindex-com-authentication.yml
summary_line: http-bearer · 1 scheme
tags:
- Acoustics
- Building Materials
- Architecture
- Construction
- Room Acoustics
- Material Data
- MCP
- Company
---
