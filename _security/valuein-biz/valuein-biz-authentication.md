---
anonymous_access: false
api_key_in: []
api_specs:
- filename: valuein-biz-mpp-api-openapi.yml
  format: yaml
  label: Valuein Mpp API
  slug: valuein-biz-mpp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valuein-biz/openapi/valuein-biz-mpp-api-openapi.yml
auth_types: []
description: Authentication methods for Valuein APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Valuein Authentication
name_suffix: Authentication
oauth_flows: []
overview: Valuein declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Valuein
provider_slug: valuein-biz
scheme_count: 2
schemes:
- evidence: export VALUEIN_API_KEY = "your_token"
  how_to_obtain: Obtain an API key from the Valuein developer portal and set it via the VALUEIN_API_KEY environment variable or pass it to ValueinClient(api_key="your_token").
  name: VALUEIN_API_KEY
  type: apiKey
- evidence: 'Every request carries Authorization: Bearer <token> .'
  header: Authorization
  how_to_obtain: Tokens are provisioned on the pricing page; a free Benchmark token is available after signup.
  location: header
  name: Authorization
  type: http-bearer
slug: valuein-biz-authentication
source_filename: valuein-biz-authentication.yml
source_heading: Authentication Profile
source_url: https://valuein.biz/developers/python-sdk
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://valuein.biz/developers/python-sdk\nsources:\n- https://valuein.biz/developers/python-sdk\n- https://valuein.biz/developers/mcp\n- https://valuein.biz/examples/quickstart\ndescription: Authentication methods for Valuein APIs\nschemes:\n- type: apiKey\n  name: VALUEIN_API_KEY\n  evidence: export VALUEIN_API_KEY = \"your_token\"\n  how_to_obtain: Obtain an API key from the Valuein developer portal and set it via the VALUEIN_API_KEY environment variable or pass it to ValueinClient(api_key=\"your_token\").\n- type: http-bearer\n  name: Authorization\n  evidence: 'Every request carries Authorization: Bearer <token> .'\n  location: header\n  header: Authorization\n  how_to_obtain: Tokens are provisioned on the pricing page; a free Benchmark token is available after signup.\ndocs: https://valuein.biz/developers/python-sdk\n"
source_yaml_url: https://artifacts.apis.io/valuein-biz/authentication/valuein-biz-authentication.yml
summary_line: 2 schemes
tags:
- SEC Data
- point‑in‑time fundamentals
- Financial Data API
- AI Agents
- Investment Research
---
