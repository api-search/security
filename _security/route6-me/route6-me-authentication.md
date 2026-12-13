---
anonymous_access: false
api_key_in: []
api_specs:
- filename: route6-me-openapi-generated.yml
  format: yaml
  label: Route6 API
  slug: route6-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/route6-me/openapi/_ae-authored/route6-me-openapi-generated.yml
auth_types: []
description: Authentication for Route6 APIs
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Route6 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Route6 declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Route6
provider_slug: route6-me
scheme_count: 1
schemes:
- evidence: '"Authorization" : "Bearer sk_a6_your_key_here"'
  header: Authorization
  how_to_obtain: Get your API key from the dashboard (starts with sk_a6_) and use it as a Bearer token in the Authorization header.
  location: header
  name: Authorization
  type: http-bearer
slug: route6-me-authentication
source_filename: route6-me-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.route6.me/quick-start/r6me
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.route6.me/quick-start/r6me\nsources:\n- https://docs.route6.me/quick-start/r6me\n- https://docs.route6.me/quick-start/container\n- https://docs.route6.me/quick-start/serverless\n- https://docs.route6.me/quick-start/agent-team\ndescription: Authentication for Route6 APIs\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: '\"Authorization\" : \"Bearer sk_a6_your_key_here\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Get your API key from the dashboard (starts with sk_a6_) and use it as a Bearer token in the Authorization header.\ndocs: https://docs.route6.me/quick-start/r6me\n"
source_yaml_url: https://artifacts.apis.io/route6-me/authentication/route6-me-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Networking
- VPN
- Private Network
- Agents
---
