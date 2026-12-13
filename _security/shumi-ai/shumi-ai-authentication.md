---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shumi-ai-account-api-openapi.yml
  format: yaml
  label: Shumi AI Account API
  slug: shumi-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-account-api-openapi.yml
- filename: shumi-ai-ask-api-openapi.yml
  format: yaml
  label: Shumi AI Ask API
  slug: shumi-ai-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-ask-api-openapi.yml
- filename: shumi-ai-categories-api-openapi.yml
  format: yaml
  label: Shumi AI Categories API
  slug: shumi-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-categories-api-openapi.yml
- filename: shumi-ai-coins-api-openapi.yml
  format: yaml
  label: Shumi AI Coins API
  slug: shumi-ai-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-coins-api-openapi.yml
- filename: shumi-ai-market-api-openapi.yml
  format: yaml
  label: Shumi AI Market API
  slug: shumi-ai-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-market-api-openapi.yml
- filename: shumi-ai-rwa-api-openapi.yml
  format: yaml
  label: Shumi AI RWA API
  slug: shumi-ai-rwa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-rwa-api-openapi.yml
- filename: shumi-ai-sentiment-api-openapi.yml
  format: yaml
  label: Shumi AI Sentiment API
  slug: shumi-ai-sentiment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-sentiment-api-openapi.yml
- filename: shumi-ai-streaming-api-openapi.yml
  format: yaml
  label: Shumi AI Streaming API
  slug: shumi-ai-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-streaming-api-openapi.yml
- filename: shumi-ai-tracking-api-openapi.yml
  format: yaml
  label: Shumi AI Tracking API
  slug: shumi-ai-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-tracking-api-openapi.yml
- filename: shumi-ai-trade-decisions-api-openapi.yml
  format: yaml
  label: Shumi AI Trade decisions API
  slug: shumi-ai-trade-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-trade-decisions-api-openapi.yml
- filename: shumi-ai-unlocks-api-openapi.yml
  format: yaml
  label: Shumi AI Unlocks API
  slug: shumi-ai-unlocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-unlocks-api-openapi.yml
auth_types: []
description: Authentication for Shumi API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Shumi AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shumi AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Shumi AI
provider_slug: shumi-ai
scheme_count: 1
schemes:
- evidence: An API key (`shumi_sk_…`) or a session JWT. Create a key with `shumi login` and `shumi keys create`.
  header: Authorization
  how_to_obtain: Create a key with `shumi login` and `shumi keys create` (or obtain a session JWT via `shumi login`).
  location: header
  name: bearerAuth
  type: http-bearer
slug: shumi-ai-authentication
source_filename: shumi-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.shumi.ai/api-reference/tracking/tracked-token-holder-counts.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.shumi.ai/api-reference/tracking/tracked-token-holder-counts.md\nsources:\n- https://docs.shumi.ai/api-reference/tracking/tracked-token-holder-counts.md\n- https://docs.shumi.ai/api-reference/unlocks/token-unlocks-for-one-coin.md\n- https://docs.shumi.ai/quickstart.md\ndescription: Authentication for Shumi API\nschemes:\n- type: http-bearer\n  name: bearerAuth\n  evidence: An API key (`shumi_sk_…`) or a session JWT. Create a key with `shumi login` and `shumi keys create`.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key with `shumi login` and `shumi keys create` (or obtain a session JWT via `shumi login`).\ndocs: https://docs.shumi.ai/api-reference/tracking/tracked-token-holder-counts.md\n"
source_yaml_url: https://artifacts.apis.io/shumi-ai/authentication/shumi-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Cryptocurrency
- Market Analysis
- Trading
---
