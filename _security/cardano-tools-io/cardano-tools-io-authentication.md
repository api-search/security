---
anonymous_access: true
api_key_in: []
api_specs:
- filename: cardano-tools-io-address-api-openapi.yml
  format: yaml
  label: Cardano Tools Address API
  slug: cardano-tools-io-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardano-tools-io/openapi/cardano-tools-io-address-api-openapi.yml
- filename: cardano-tools-io-asset-api-openapi.yml
  format: yaml
  label: Cardano Tools Asset API
  slug: cardano-tools-io-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardano-tools-io/openapi/cardano-tools-io-asset-api-openapi.yml
- filename: cardano-tools-io-block-api-openapi.yml
  format: yaml
  label: Cardano Tools Block API
  slug: cardano-tools-io-block-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardano-tools-io/openapi/cardano-tools-io-block-api-openapi.yml
- filename: cardano-tools-io-epoch-api-openapi.yml
  format: yaml
  label: Cardano Tools Epoch API
  slug: cardano-tools-io-epoch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardano-tools-io/openapi/cardano-tools-io-epoch-api-openapi.yml
- filename: cardano-tools-io-governance-api-openapi.yml
  format: yaml
  label: Cardano Tools Governance API
  slug: cardano-tools-io-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardano-tools-io/openapi/cardano-tools-io-governance-api-openapi.yml
- filename: cardano-tools-io-network-api-openapi.yml
  format: yaml
  label: Cardano Tools Network API
  slug: cardano-tools-io-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardano-tools-io/openapi/cardano-tools-io-network-api-openapi.yml
- filename: cardano-tools-io-pool-api-openapi.yml
  format: yaml
  label: Cardano Tools Pool API
  slug: cardano-tools-io-pool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardano-tools-io/openapi/cardano-tools-io-pool-api-openapi.yml
- filename: cardano-tools-io-rest-handler-api-openapi.yml
  format: yaml
  label: Cardano Tools Rest Handler API
  slug: cardano-tools-io-rest-handler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardano-tools-io/openapi/cardano-tools-io-rest-handler-api-openapi.yml
- filename: cardano-tools-io-script-api-openapi.yml
  format: yaml
  label: Cardano Tools Script API
  slug: cardano-tools-io-script-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardano-tools-io/openapi/cardano-tools-io-script-api-openapi.yml
- filename: cardano-tools-io-stake-account-api-openapi.yml
  format: yaml
  label: Cardano Tools Stake Account API
  slug: cardano-tools-io-stake-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardano-tools-io/openapi/cardano-tools-io-stake-account-api-openapi.yml
- filename: cardano-tools-io-transactions-api-openapi.yml
  format: yaml
  label: Cardano Tools Transactions API
  slug: cardano-tools-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardano-tools-io/openapi/cardano-tools-io-transactions-api-openapi.yml
auth_types:
- none
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Cardano Tools Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cardano Tools secures its APIs with none and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Cardano Tools
provider_slug: cardano-tools-io
scheme_count: 2
schemes:
- applies_to:
  - https://koios.cardano-tools.io/api/v1
  - https://submit.cardano-tools.io
  - https://cardano-tools.io/api/mcp
  - https://x402.cardano-tools.io
  description: '"No token needed; limits per IP" (Koios page); "free to use and without a token" (Submit page); "No account and no key" / "Streamable HTTP, without sessions and without sign-in" (MCP page); "There is no account and no API key." (x402 page).'
  name: anonymous
  sources:
  - https://cardano-tools.io/koios
  - https://cardano-tools.io/submit
  - https://cardano-tools.io/mcp
  - https://x402.cardano-tools.io/
  type: none
- bearerFormat: JWT
  description: JWT Bearer Auth token generated via https://koios.rest Profile page. Using this token value allows consumers to use higher limits than public unauthenticated requests.
  name: bearerAuth
  note: 'Inherited from the upstream Koios spec (security [{}, {bearerAuth: []}], so anonymous is allowed); not described by Cardano Tools for its own instance.'
  optional: true
  scheme: bearer
  sources:
  - openapi/cardano-tools-io-koios-openapi.yml
  type: http
slug: cardano-tools-io-authentication
source_filename: cardano-tools-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://cardano-tools.io/koios\ndocs: https://cardano-tools.io/koios\nsummary:\n  types:\n  - none\n  - http\n  note: The Cardano Tools Koios instance, Submit API, MCP server and x402 facilitator are all documented as usable with no account, key or token. The Koios OpenAPI (republished from the upstream Koios project) still declares an optional bearerAuth scheme whose description points to koios.rest; Cardano Tools' own docs do not say its instance honours that token.\nschemes:\n- name: anonymous\n  type: none\n  description: '\"No token needed; limits per IP\" (Koios page); \"free to use and without a token\" (Submit page); \"No account and no key\" / \"Streamable HTTP, without sessions and without sign-in\" (MCP page); \"There is no account and no API key.\" (x402 page).'\n  applies_to:\n  - https://koios.cardano-tools.io/api/v1\n  - https://submit.cardano-tools.io\n  - https://cardano-tools.io/api/mcp\n  - https://x402.cardano-tools.io\n\
  \  sources:\n  - https://cardano-tools.io/koios\n  - https://cardano-tools.io/submit\n  - https://cardano-tools.io/mcp\n  - https://x402.cardano-tools.io/\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  optional: true\n  description: JWT Bearer Auth token generated via https://koios.rest Profile page. Using this token value allows consumers to use higher limits than public unauthenticated requests.\n  note: 'Inherited from the upstream Koios spec (security [{}, {bearerAuth: []}], so anonymous is allowed); not described by Cardano Tools for its own instance.'\n  sources:\n  - openapi/cardano-tools-io-koios-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/cardano-tools-io/authentication/cardano-tools-io-authentication.yml
summary_line: none/http · 2 schemes
tags:
- Company
- Cardano
- Blockchain
- Staking
- NFT
- Koios
- MCP
- Open Source
- Governance
---
