---
anonymous_access: false
api_key_in: []
api_specs:
- filename: portfolio123-openapi-generated.yml
  format: yaml
  label: Portfolio123 API
  slug: portfolio123-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portfolio123/openapi/_ae-authored/portfolio123-openapi-generated.yml
auth_types: []
description: Authentication for Portfolio123 API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Portfolio123 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Portfolio123 declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Portfolio123
provider_slug: portfolio123
scheme_count: 1
schemes:
- evidence: Obtain an access token to authorize requests.
  how_to_obtain: POST /auth with a JSON body containing "apiId" and "apiKey" returns a plain‑text access token. The token’s lifespan (in seconds) is returned in the "X-Expires-In" response header.
  location: body
  name: API Key Authentication
  type: other
slug: portfolio123-authentication
source_filename: portfolio123-authentication.yml
source_heading: Authentication Profile
source_url: https://api.portfolio123.com/docs/index.html#/Authenticate/authenticate
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.portfolio123.com/docs/index.html#/Authenticate/authenticate\nsources:\n- https://api.portfolio123.com/docs/index.html#/Authenticate/authenticate\n- https://api.portfolio123.com/docs/index.html\ndescription: Authentication for Portfolio123 API\nschemes:\n- type: other\n  name: API Key Authentication\n  evidence: Obtain an access token to authorize requests.\n  location: body\n  how_to_obtain: POST /auth with a JSON body containing \"apiId\" and \"apiKey\" returns a plain‑text access token. The token’s lifespan (in seconds)\n    is returned in the \"X-Expires-In\" response header.\ndocs: https://api.portfolio123.com/docs/index.html#/Authenticate/authenticate\n"
source_yaml_url: https://artifacts.apis.io/portfolio123/authentication/portfolio123-authentication.yml
summary_line: 1 scheme
tags:
- Research Tools
- Data Mining
- Artificial Intelligence
- Consulting Services
- Quantitative Investing
---
