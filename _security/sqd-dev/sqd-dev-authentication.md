---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sqd-dev-datasets-api-openapi.yml
  format: yaml
  label: SQD Datasets API
  slug: sqd-dev-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sqd-dev/openapi/sqd-dev-datasets-api-openapi.yml
- filename: sqd-dev-streaming-api-openapi.yml
  format: yaml
  label: SQD Streaming API
  slug: sqd-dev-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sqd-dev/openapi/sqd-dev-streaming-api-openapi.yml
auth_types: []
description: Authentication for the SQD Portal API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SQD Authentication
name_suffix: Authentication
oauth_flows: []
overview: SQD declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SQD
provider_slug: sqd-dev
scheme_count: 1
schemes:
- evidence: authenticated with an API key
  how_to_obtain: Create or view API keys on the SQD Portal keys page (https://portal.sqd.dev/app/keys)
  name: API Key
  type: apiKey
slug: sqd-dev-authentication
source_filename: sqd-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://portal.sqd.dev/app/keys
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://portal.sqd.dev/app/keys\nsources:\n- https://portal.sqd.dev/app/keys\n- https://docs.sqd.dev/en/network/procuring-sqd\n- https://docs.sqd.dev/en/portal/evm/quickstart.md\n- https://docs.sqd.dev/en/sdk/pipes-sdk/evm/quickstart.md\ndescription: Authentication for the SQD Portal API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: authenticated with an API key\n  how_to_obtain: Create or view API keys on the SQD Portal keys page (https://portal.sqd.dev/app/keys)\ndocs: https://portal.sqd.dev/app/keys\n"
source_yaml_url: https://artifacts.apis.io/sqd-dev/authentication/sqd-dev-authentication.yml
summary_line: 1 scheme
tags:
- Blockchain
- Data
- Onchain
- Developers
---
