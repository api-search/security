---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hyperpodium-xyz-openapi-generated.yml
  format: yaml
  label: HyperPodium API
  slug: hyperpodium-xyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperpodium-xyz/openapi/_ae-authored/hyperpodium-xyz-openapi-generated.yml
auth_types:
- http-bearer
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: HyperPodium Authentication
name_suffix: Authentication
oauth_flows: []
overview: HyperPodium secures its APIs with http-bearer across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: HyperPodium
provider_slug: hyperpodium-xyz
scheme_count: 1
schemes:
- evidence: 'Send it as Authorization: Bearer hp_read_… to any /api/v1 endpoint.'
  header: Authorization
  how_to_obtain: Create a read key on the developer portal after signing in.
  location: header
  name: Read Key
  type: http-bearer
slug: hyperpodium-xyz-authentication
source_filename: hyperpodium-xyz-authentication.yml
source_heading: Authentication Profile
source_url: https://hyperpodium.xyz/developers/bots/listing
source_yaml: "generated: '2026-12-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://hyperpodium.xyz/developers/bots/listing\nsources:\n- https://hyperpodium.xyz/developers/bots/listing\n- https://hyperpodium.xyz/developers/bots/api\nschemes:\n- type: http-bearer\n  name: Read Key\n  evidence: 'Send it as Authorization: Bearer hp_read_… to any /api/v1 endpoint.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a read key on the developer portal after signing in.\ndocs: https://hyperpodium.xyz/developers/bots/listing\n"
source_yaml_url: https://artifacts.apis.io/hyperpodium-xyz/authentication/hyperpodium-xyz-authentication.yml
summary_line: http-bearer · 1 scheme
tags:
- Company
- Trading
- Crypto
- Analytics
- Visualization
---
