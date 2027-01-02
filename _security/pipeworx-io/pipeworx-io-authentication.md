---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pipeworx-io-ask-api-openapi.yml
  format: yaml
  label: Pipeworx Ask API
  slug: pipeworx-io-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeworx-io/openapi/pipeworx-io-ask-api-openapi.yml
- filename: pipeworx-io-facts-api-openapi.yml
  format: yaml
  label: Pipeworx Facts API
  slug: pipeworx-io-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeworx-io/openapi/pipeworx-io-facts-api-openapi.yml
- filename: pipeworx-io-llms-txt-api-openapi.yml
  format: yaml
  label: Pipeworx Llms.txt API
  slug: pipeworx-io-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeworx-io/openapi/pipeworx-io-llms-txt-api-openapi.yml
- filename: pipeworx-io-tools-api-openapi.yml
  format: yaml
  label: Pipeworx Tools API
  slug: pipeworx-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeworx-io/openapi/pipeworx-io-tools-api-openapi.yml
auth_types: []
description: Pipeworx uses an optional API key passed as a query parameter for higher rate limits.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pipeworx Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pipeworx declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pipeworx
provider_slug: pipeworx-io
scheme_count: 1
schemes:
- evidence: Add ?apikey=YOUR_KEY for higher limits, or sign in for an account tier.
  how_to_obtain: Obtain a key by signing up for a Pipeworx account.
  location: query
  name: apikey
  type: apiKey
slug: pipeworx-io-authentication
source_filename: pipeworx-io-authentication.yml
source_heading: Authentication Profile
source_url: https://pipeworx.io/docs/getting-started/ai-agents/
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pipeworx.io/docs/getting-started/ai-agents/\nsources:\n- https://pipeworx.io/docs/getting-started/ai-agents/\n- https://pipeworx.io/docs/getting-started/\n- https://pipeworx.io/docs/getting-started/teach-your-agent/\n- https://pipeworx.io/docs/getting-started/pipeworx-101/\ndescription: Pipeworx uses an optional API key passed as a query parameter for higher rate limits.\nschemes:\n- type: apiKey\n  name: apikey\n  evidence: Add ?apikey=YOUR_KEY for higher limits, or sign in for an account tier.\n  location: query\n  how_to_obtain: Obtain a key by signing up for a Pipeworx account.\ndocs: https://pipeworx.io/docs/getting-started/ai-agents/\n"
source_yaml_url: https://artifacts.apis.io/pipeworx-io/authentication/pipeworx-io-authentication.yml
summary_line: 1 scheme
tags:
- Data
- Artificial Intelligence
- Platform
- Real-Time
- Aggregation
---
