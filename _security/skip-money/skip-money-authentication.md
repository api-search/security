---
anonymous_access: false
api_key_in: []
api_specs:
- filename: skip-money-fungible-api-openapi.yml
  format: yaml
  label: Skip Fungible API
  slug: skip-money-fungible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skip-money/openapi/skip-money-fungible-api-openapi.yml
- filename: skip-money-info-api-openapi.yml
  format: yaml
  label: Skip Info API
  slug: skip-money-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skip-money/openapi/skip-money-info-api-openapi.yml
- filename: skip-money-transaction-api-openapi.yml
  format: yaml
  label: Skip Transaction API
  slug: skip-money-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skip-money/openapi/skip-money-transaction-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Skip Authentication
name_suffix: Authentication
oauth_flows: []
overview: Skip declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Skip
provider_slug: skip-money
scheme_count: 1
schemes:
- description: Pass the API key in every call to the Skip Go API using the `authorization` HTTP header (raw key, no prefix shown in the docs example).
  in: header
  name: authorization
  obtain: Open a support ticket on the Interchain Discord and ask for an API key; Skip does not store the raw key, so it must be saved at creation.
  optional: true
  type: apiKey
slug: skip-money-authentication
source_filename: skip-money-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.cosmos.network/skip-go/general/api-keys.md\ndocs: https://docs.cosmos.network/skip-go/general/api-keys.md\nschemes:\n- type: apiKey\n  in: header\n  name: authorization\n  description: Pass the API key in every call to the Skip Go API using the `authorization` HTTP header (raw key, no prefix shown in the docs example).\n  optional: true\n  obtain: Open a support ticket on the Interchain Discord and ask for an API key; Skip does not store the raw key, so it must be saved at creation.\nunauthenticated_access: Technically, you can access most of the basic functionality of the Skip Go API without an API key.\ndeprecated_schemes:\n- name: client_id\n  in: request parameter\n  status: fully deprecated, replaced by API keys\nsdk: '@skip-go/client v1.0.0+ sets the key through setApiOptions or setClientOptions and sends it in the authorization header.'\nnote: The OpenAPI (openapi/skip-money-openapi.yml) declares no securitySchemes.\
  \ The FAQ still says to pass the key with the client_id parameter, which contradicts the API-keys page.\n"
source_yaml_url: https://artifacts.apis.io/skip-money/authentication/skip-money-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Blockchain
- Cosmos
- Cross-Chain
- Interoperability
- DeFi
- Oracles
- Web3
---
