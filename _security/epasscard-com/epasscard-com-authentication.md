---
anonymous_access: false
api_key_in: []
api_specs:
- filename: epasscard-com-openapi-generated.yml
  format: yaml
  label: EpassCard API
  slug: epasscard-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epasscard-com/openapi/_ae-authored/epasscard-com-openapi-generated.yml
auth_types: []
description: EpassCard uses an API key for authentication.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: EpassCard Authentication
name_suffix: Authentication
oauth_flows: []
overview: EpassCard declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: EpassCard
provider_slug: epasscard-com
scheme_count: 1
schemes:
- evidence: Send it with every call Put it in a header named x-api-key .
  header: x-api-key
  how_to_obtain: Create a key in the dashboard under Developers and copy it.
  location: header
  name: API Key
  type: apiKey
slug: epasscard-com-authentication
source_filename: epasscard-com-authentication.yml
source_heading: Authentication Profile
source_url: https://app.epasscard.com/docs/your-api-key
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://app.epasscard.com/docs/your-api-key\nsources:\n- https://app.epasscard.com/docs/your-api-key\ndescription: EpassCard uses an API key for authentication.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Send it with every call Put it in a header named x-api-key .\n  location: header\n  header: x-api-key\n  how_to_obtain: Create a key in the dashboard under Developers and copy it.\ndocs: https://app.epasscard.com/docs/your-api-key\n"
source_yaml_url: https://artifacts.apis.io/epasscard-com/authentication/epasscard-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Wallet
- Pass
- DigitalCards
- Integration
---
