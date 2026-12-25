---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: proxymock-io-jobs-api-openapi.yml
  format: yaml
  label: proxymock Jobs API
  slug: proxymock-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymock-io/openapi/proxymock-io-jobs-api-openapi.yml
- filename: proxymock-io-meta-api-openapi.yml
  format: yaml
  label: proxymock Meta API
  slug: proxymock-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymock-io/openapi/proxymock-io-meta-api-openapi.yml
- filename: proxymock-io-mocks-api-openapi.yml
  format: yaml
  label: proxymock Mocks API
  slug: proxymock-io-mocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymock-io/openapi/proxymock-io-mocks-api-openapi.yml
- filename: proxymock-io-replays-api-openapi.yml
  format: yaml
  label: proxymock Replays API
  slug: proxymock-io-replays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymock-io/openapi/proxymock-io-replays-api-openapi.yml
- filename: proxymock-io-snapshots-api-openapi.yml
  format: yaml
  label: proxymock Snapshots API
  slug: proxymock-io-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymock-io/openapi/proxymock-io-snapshots-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: proxymock Authentication
name_suffix: Authentication
oauth_flows: []
overview: proxymock secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: proxymock
provider_slug: proxymock-io
scheme_count: 2
schemes:
- description: The server's access token. Required when the server listens beyond loopback with `--host`. Set it with `--token` or `PROXYMOCK_MCP_TOKEN`; otherwise the server generates one and writes it to the ready file.
  env_vars:
  - PROXYMOCK_MCP_TOKEN
  in: header
  name: proxymockToken
  notes: On loopback the token is present only when --token or PROXYMOCK_MCP_TOKEN sets one. The ready file holding it is written with mode 0600. The /v1/docs page opens without the token.
  parameter: X-Proxymock-Token
  sources:
  - openapi/proxymock-io-openapi.yml
  - https://docs.speedscale.com/proxymock/guides/rest-api/
  type: apiKey
- description: A Speedscale API key. Cloud operations, such as listing or pulling snapshots, run as that key's user. Without it, the server uses the login of the machine it runs on, from `proxymock init`. A key that does not resolve gets no cloud access, and operations that only touch this machine still work.
  env_vars:
  - SPEEDSCALE_API_KEY
  name: speedscaleApiKey
  scheme: bearer
  sources:
  - openapi/proxymock-io-openapi.yml
  - https://docs.speedscale.com/proxymock/guides/rest-api/
  type: http
slug: proxymock-io-authentication
source_filename: proxymock-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.speedscale.com/proxymock/guides/rest-api/\ndocs: https://docs.speedscale.com/proxymock/guides/rest-api/#authenticate\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: proxymockToken\n  type: apiKey\n  in: header\n  parameter: X-Proxymock-Token\n  description: \"The server's access token. Required when the server listens beyond loopback with `--host`. Set it with `--token` or `PROXYMOCK_MCP_TOKEN`; otherwise the server generates one and writes it to the ready file.\"\n  env_vars:\n  - PROXYMOCK_MCP_TOKEN\n  notes: On loopback the token is present only when --token or PROXYMOCK_MCP_TOKEN sets one. The ready file holding it is written with mode 0600. The /v1/docs page opens without the token.\n  sources:\n  - openapi/proxymock-io-openapi.yml\n  - https://docs.speedscale.com/proxymock/guides/rest-api/\n- name: speedscaleApiKey\n  type: http\n  scheme: bearer\n  description: \"\
  A Speedscale API key. Cloud operations, such as listing or pulling snapshots, run as that key's user. Without it, the server uses the login of the machine it runs on, from `proxymock init`. A key that does not resolve gets no cloud access, and operations that only touch this machine still work.\"\n  env_vars:\n  - SPEEDSCALE_API_KEY\n  sources:\n  - openapi/proxymock-io-openapi.yml\n  - https://docs.speedscale.com/proxymock/guides/rest-api/\n"
source_yaml_url: https://artifacts.apis.io/proxymock-io/authentication/proxymock-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- API Mocking
- Traffic Replay
- Service Virtualization
- CLI
- Testing
- CI/CD
---
