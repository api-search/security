---
anonymous_access: false
api_key_in: []
api_specs:
- filename: platformdtc-com-openapi-generated.yml
  format: yaml
  label: PlatformDTC API
  slug: platformdtc-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/platformdtc-com/openapi/_ae-authored/platformdtc-com-openapi-generated.yml
auth_types: []
description: Authentication - PlatformDTC
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PlatformDTC Authentication
name_suffix: Authentication
oauth_flows: []
overview: PlatformDTC declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PlatformDTC
provider_slug: platformdtc-com
scheme_count: 1
schemes:
- evidence: 'A key is a string shaped sq_agt_<random> . Send it on every request: -H "X-Agent-Key: sq_agt_xxx" # or, equivalently: -H "Authorization: Bearer sq_agt_xxx"'
  header: X-Agent-Key
  how_to_obtain: Create via Agents → Access → API keys in the PlatformDTC dashboard.
  location: header
  name: Service-account key
  type: apiKey
slug: platformdtc-com-authentication
source_filename: platformdtc-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.platformdtc.com/get-started/authentication/
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.platformdtc.com/get-started/authentication/\nsources:\n- https://docs.platformdtc.com/get-started/authentication/\n- https://docs.platformdtc.com/themes/oauth/\n- https://docs.platformdtc.com/partners/oauth/\n- https://docs.platformdtc.com/api-reference/ads/begin-metagoogletiktok-oauth%3B-returns-an-auth_url-for-the-human-to-authorize/\ndescription: Authentication - PlatformDTC\nschemes:\n- type: apiKey\n  name: Service-account key\n  evidence: 'A key is a string shaped sq_agt_<random> . Send it on every request: -H \"X-Agent-Key: sq_agt_xxx\" # or, equivalently: -H \"Authorization:\n    Bearer sq_agt_xxx\"'\n  location: header\n  header: X-Agent-Key\n  how_to_obtain: Create via Agents → Access → API keys in the PlatformDTC dashboard.\ndocs: https://docs.platformdtc.com/get-started/authentication/\nnote: 3 extracted row(s) were dropped because their quote was not on\
  \ the page.\n"
source_yaml_url: https://artifacts.apis.io/platformdtc-com/authentication/platformdtc-com-authentication.yml
summary_line: 1 scheme
tags:
- E-Commerce
- Artificial Intelligence
- Payments
- Subscription
- Checkout
- Merchant Platform
- Direct to Consumer
---
