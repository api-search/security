---
anonymous_access: false
api_key_in: []
api_specs:
- filename: maintouch-openapi-generated.yml
  format: yaml
  label: Maintouch API
  slug: maintouch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maintouch/openapi/_ae-authored/maintouch-openapi-generated.yml
auth_types: []
description: Authentication schemes for Maintouch API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Maintouch Authentication
name_suffix: Authentication
oauth_flows: []
overview: Maintouch declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Maintouch
provider_slug: maintouch
scheme_count: 1
schemes:
- evidence: Every request requires an API key passed as a Bearer token in the Authorization header.
  header: Authorization
  how_to_obtain: Create an API key in the Maintouch dashboard (Developers > API keys) and copy the key that starts with mt_live_.
  location: header
  name: API key Bearer token
  type: http-bearer
slug: maintouch-authentication
source_filename: maintouch-authentication.yml
source_heading: Authentication Profile
source_url: https://app.maintouch.com/sign-in
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://app.maintouch.com/sign-in\nsources:\n- https://app.maintouch.com/sign-in\n- https://maintouch.com/docs/api/authentication\ndescription: Authentication schemes for Maintouch API\nschemes:\n- type: http-bearer\n  name: API key Bearer token\n  evidence: Every request requires an API key passed as a Bearer token in the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Maintouch dashboard (Developers > API keys) and copy the key that starts with mt_live_.\ndocs: https://app.maintouch.com/sign-in\n"
source_yaml_url: https://artifacts.apis.io/maintouch/authentication/maintouch-authentication.yml
summary_line: 1 scheme
tags:
- Company
- SEO
- Marketing
- Artificial Intelligence
- Platform
---
