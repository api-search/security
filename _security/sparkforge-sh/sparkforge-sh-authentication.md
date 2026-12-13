---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sparkforge-sh-openapi-generated.yml
  format: yaml
  label: SparkForge API
  slug: sparkforge-sh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparkforge-sh/openapi/_ae-authored/sparkforge-sh-openapi-generated.yml
auth_types: []
description: Authentication schemes extracted from SparkForge documentation.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SparkForge Authentication
name_suffix: Authentication
oauth_flows: []
overview: SparkForge declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SparkForge
provider_slug: sparkforge-sh
scheme_count: 1
schemes:
- evidence: '-H "X-PAYMENT: <x402-payment-token>"'
  header: X-PAYMENT
  location: header
  name: X-PAYMENT
  type: apiKey
slug: sparkforge-sh-authentication
source_filename: sparkforge-sh-authentication.yml
source_heading: Authentication Profile
source_url: https://sparkforge.sh/docs/token-research
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sparkforge.sh/docs/token-research\nsources:\n- https://sparkforge.sh/docs/token-research\ndescription: Authentication schemes extracted from SparkForge documentation.\nschemes:\n- type: apiKey\n  name: X-PAYMENT\n  evidence: '-H \"X-PAYMENT: <x402-payment-token>\"'\n  location: header\n  header: X-PAYMENT\ndocs: https://sparkforge.sh/docs/token-research\n"
source_yaml_url: https://artifacts.apis.io/sparkforge-sh/authentication/sparkforge-sh-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Utilities
- Payments
- Blockchain
- No Auth
---
