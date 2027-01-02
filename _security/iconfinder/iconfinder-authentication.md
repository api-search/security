---
anonymous_access: false
api_key_in: []
api_specs:
- filename: iconfinder-openapi-generated.yml
  format: yaml
  label: Iconfinder API
  slug: iconfinder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iconfinder/openapi/_ae-authored/iconfinder-openapi-generated.yml
auth_types: []
description: API key authentication via HTTP header
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Iconfinder Authentication
name_suffix: Authentication
oauth_flows: []
overview: Iconfinder declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Iconfinder
provider_slug: iconfinder
scheme_count: 1
schemes:
- evidence: Magnific API uses API keys to authenticate requests. You need to include your API key in the header of every API request to access the Magnific resources.
  header: x-magnific-api-key
  how_to_obtain: Learn how to obtain an API key
  location: header
  name: x-magnific-api-key
  type: apiKey
slug: iconfinder-authentication
source_filename: iconfinder-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.magnific.com/api-reference/analytics/team-api-keys
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.magnific.com/api-reference/analytics/team-api-keys\nsources:\n- https://docs.magnific.com/api-reference/analytics/team-api-keys\n- https://docs.magnific.com/api-reference/v2/budgets/api-key-credit-limit\n- https://docs.magnific.com/api-reference/v2/team/api-keys\n- https://docs.magnific.com/authentication\ndescription: API key authentication via HTTP header\nschemes:\n- type: apiKey\n  name: x-magnific-api-key\n  evidence: Magnific API uses API keys to authenticate requests. You need to include your API key in the header of every API request to access\n    the Magnific resources.\n  location: header\n  header: x-magnific-api-key\n  how_to_obtain: Learn how to obtain an API key\ndocs: https://docs.magnific.com/api-reference/analytics/team-api-keys\n"
source_yaml_url: https://artifacts.apis.io/iconfinder/authentication/iconfinder-authentication.yml
summary_line: 1 scheme
tags:
- Public APIs
- Icons
- Design
- Search
- Downloads
- Illustration
---
