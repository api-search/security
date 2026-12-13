---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wagyu-xyz-activity-api-openapi.yml
  format: yaml
  label: Wagyu Swap Activity API
  slug: wagyu-xyz-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-activity-api-openapi.yml
- filename: wagyu-xyz-bridge-api-openapi.yml
  format: yaml
  label: Wagyu Swap Bridge API
  slug: wagyu-xyz-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-bridge-api-openapi.yml
- filename: wagyu-xyz-coinflip-api-openapi.yml
  format: yaml
  label: Wagyu Swap Coinflip API
  slug: wagyu-xyz-coinflip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-coinflip-api-openapi.yml
- filename: wagyu-xyz-config-api-openapi.yml
  format: yaml
  label: Wagyu Swap Config API
  slug: wagyu-xyz-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-config-api-openapi.yml
- filename: wagyu-xyz-orders-api-openapi.yml
  format: yaml
  label: Wagyu Swap Orders API
  slug: wagyu-xyz-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-orders-api-openapi.yml
- filename: wagyu-xyz-points-api-openapi.yml
  format: yaml
  label: Wagyu Swap Points API
  slug: wagyu-xyz-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-points-api-openapi.yml
- filename: wagyu-xyz-stats-api-openapi.yml
  format: yaml
  label: Wagyu Swap Stats API
  slug: wagyu-xyz-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-stats-api-openapi.yml
- filename: wagyu-xyz-swaps-api-openapi.yml
  format: yaml
  label: Wagyu Swap Swaps API
  slug: wagyu-xyz-swaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-swaps-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Wagyu Swap Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wagyu Swap declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Wagyu Swap
provider_slug: wagyu-xyz
scheme_count: 1
schemes:
- evidence: 'Send it as a header on quote and create requests:


    ```http

    X-Integrator-Key: wg_YOUR_KEY

    ```'
  header: X-Integrator-Key
  location: header
  name: Integrator Key
  type: apiKey
slug: wagyu-xyz-authentication
source_filename: wagyu-xyz-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.wagyu.xyz/authentication.md
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.wagyu.xyz/authentication.md\nsources:\n- https://docs.wagyu.xyz/authentication.md\n- https://docs.wagyu.xyz/chains.md\n- https://docs.wagyu.xyz/api-reference/get-swap-asset-tokens.md\n- https://docs.wagyu.xyz/getting-started.md\nschemes:\n- type: apiKey\n  name: Integrator Key\n  evidence: 'Send it as a header on quote and create requests:\n\n\n    ```http\n\n    X-Integrator-Key: wg_YOUR_KEY\n\n    ```'\n  location: header\n  header: X-Integrator-Key\ndocs: https://docs.wagyu.xyz/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/wagyu-xyz/authentication/wagyu-xyz-authentication.yml
summary_line: 1 scheme
tags:
- Finance
- Cryptocurrency
- Decentralized
- Swap
- Privacy
---
