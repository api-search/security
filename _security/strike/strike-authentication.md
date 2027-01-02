---
anonymous_access: false
api_key_in: []
api_specs:
- filename: strike-openapi-generated.yml
  format: yaml
  label: Strike API
  slug: strike-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strike/openapi/_ae-authored/strike-openapi-generated.yml
auth_types: []
description: Authentication methods for Strike API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Strike Authentication
name_suffix: Authentication
oauth_flows: []
overview: Strike declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Strike
provider_slug: strike
scheme_count: 2
schemes:
- evidence: To begin making an API request, add the API key to the request header’s authorization, in place of the `<API_KEY>`, and ensure the `<ENVIRONMENT>` is set to `api.strike.me`.
  header: Authorization
  how_to_obtain: Create an API key in the Strike Dashboard (https://dashboard.strike.me/).
  location: header
  name: Authorization
  type: http-bearer
- evidence: Strike OAuth Connect leverages OAuth 2.0 and OpenID Connect, both industry-standard protocols, to facilitate authentication, authorization, and access control workflows on Strike accounts.
  how_to_obtain: Register a client, providing a client secret and redirect URLs, then implement an OAuth 2.0 flow.
  name: Strike OAuth Connect
  type: oauth2
slug: strike-authentication
source_filename: strike-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.strike.me/api-keys/overview.md
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.strike.me/api-keys/overview.md\nsources:\n- https://docs.strike.me/api-keys/overview.md\n- https://docs.strike.me/api-keys/authorization.md\n- https://docs.strike.me/strike-oauth-connect.md\ndescription: Authentication methods for Strike API\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: To begin making an API request, add the API key to the request header’s authorization, in place of the `<API_KEY>`, and ensure the\n    `<ENVIRONMENT>` is set to `api.strike.me`.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Strike Dashboard (https://dashboard.strike.me/).\n- type: oauth2\n  name: Strike OAuth Connect\n  evidence: Strike OAuth Connect leverages OAuth 2.0 and OpenID Connect, both industry-standard protocols, to facilitate authentication, authorization,\n    and access control workflows on Strike accounts.\n\
  \  how_to_obtain: Register a client, providing a client secret and redirect URLs, then implement an OAuth 2.0 flow.\ndocs: https://docs.strike.me/api-keys/overview.md\n"
source_yaml_url: https://artifacts.apis.io/strike/authentication/strike-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Bitcoin
- Financial Services
- Payments
- Lending
---
