---
anonymous_access: false
api_key_in: []
api_specs:
- filename: asyncapi.yml
  format: yaml
  label: Gumroad v2 API
  slug: v2-api
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/gumroad/refs/heads/main/asyncapi.yml
- filename: gumroad-openapi-generated.yml
  format: yaml
  label: Gumroad API
  slug: gumroad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumroad/openapi/_ae-authored/gumroad-openapi-generated.yml
auth_types: []
description: Authentication is performed by including an access token generated on the application page.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Gumroad Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gumroad declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Gumroad
provider_slug: gumroad
scheme_count: 1
schemes:
- evidence: On the application page, click Generate access token to get the token you will use with the API.
  how_to_obtain: Generate access token on the OAuth application page.
  location: query
  name: access_token
  type: apiKey
slug: gumroad-authentication
source_filename: gumroad-authentication.yml
source_heading: Authentication Profile
source_url: https://gumroad.com/api#api-authentication
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://gumroad.com/api#api-authentication\nsources:\n- https://gumroad.com/api#api-authentication\n- https://gumroad.com/api\n- https://gumroad.com/api\ndescription: Authentication is performed by including an access token generated on the application page.\nschemes:\n- type: apiKey\n  name: access_token\n  evidence: On the application page, click Generate access token to get the token you will use with the API.\n  location: query\n  how_to_obtain: Generate access token on the OAuth application page.\nnote: OAuth flow URLs, scopes, and other authentication types are not described on the referenced pages.\ndocs: https://gumroad.com/api#api-authentication\n"
source_yaml_url: https://artifacts.apis.io/gumroad/authentication/gumroad-authentication.yml
summary_line: 1 scheme
tags:
- Digital Commerce
- Creator Economy
- Digital Products
- Membership
- License Keys
- Affiliates
- E-Commerce
---
