---
anonymous_access: false
api_key_in: []
api_specs:
- filename: carbium-sh-postman-collection.json
  format: json
  label: Carbium Services JSON-RPC
  slug: carbium-services-json-rpc
  spec_type: Postman
  url: https://artifacts.apis.io/carbium-sh/postman/carbium-sh-postman-collection.json
- filename: carbium-sh-account-api-openapi.yml
  format: yaml
  label: Carbium Account API
  slug: carbium-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-account-api-openapi.yml
- filename: carbium-sh-api-key-api-openapi.yml
  format: yaml
  label: Carbium Api Key API
  slug: carbium-sh-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-api-key-api-openapi.yml
- filename: carbium-sh-auth-api-openapi.yml
  format: yaml
  label: Carbium Auth API
  slug: carbium-sh-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-auth-api-openapi.yml
- filename: carbium-sh-balance-api-openapi.yml
  format: yaml
  label: Carbium Balance API
  slug: carbium-sh-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-balance-api-openapi.yml
- filename: carbium-sh-billing-api-openapi.yml
  format: yaml
  label: Carbium Billing API
  slug: carbium-sh-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-billing-api-openapi.yml
- filename: carbium-sh-invoices-api-openapi.yml
  format: yaml
  label: Carbium Invoices API
  slug: carbium-sh-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-invoices-api-openapi.yml
- filename: carbium-sh-keys-api-openapi.yml
  format: yaml
  label: Carbium Keys API
  slug: carbium-sh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-keys-api-openapi.yml
- filename: carbium-sh-login-api-openapi.yml
  format: yaml
  label: Carbium Login API
  slug: carbium-sh-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-login-api-openapi.yml
- filename: carbium-sh-logout-api-openapi.yml
  format: yaml
  label: Carbium Logout API
  slug: carbium-sh-logout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-logout-api-openapi.yml
- filename: carbium-sh-modules-api-openapi.yml
  format: yaml
  label: Carbium Modules API
  slug: carbium-sh-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-modules-api-openapi.yml
- filename: carbium-sh-payments-api-openapi.yml
  format: yaml
  label: Carbium Payments API
  slug: carbium-sh-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-payments-api-openapi.yml
- filename: carbium-sh-plans-api-openapi.yml
  format: yaml
  label: Carbium Plans API
  slug: carbium-sh-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-plans-api-openapi.yml
- filename: carbium-sh-signup-api-openapi.yml
  format: yaml
  label: Carbium Signup API
  slug: carbium-sh-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-signup-api-openapi.yml
- filename: carbium-sh-terms-api-openapi.yml
  format: yaml
  label: Carbium Terms API
  slug: carbium-sh-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-terms-api-openapi.yml
- filename: carbium-sh-usage-api-openapi.yml
  format: yaml
  label: Carbium Usage API
  slug: carbium-sh-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-usage-api-openapi.yml
- filename: carbium-sh-webhooks-api-openapi.yml
  format: yaml
  label: Carbium Webhooks API
  slug: carbium-sh-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Carbium Authentication
name_suffix: Authentication
oauth_flows: []
overview: Carbium secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Carbium
provider_slug: carbium-sh
scheme_count: 3
schemes:
- applies_to: services.carbium.sh (RPC, DAS, WebSocket, quote, Carbon Stream)
  carriers:
  - x-api-key header
  - 'Authorization: Bearer'
  - URL path segment /<key>
  - ?api-key= query param
  - x-token header
  - WebSocket Sec-WebSocket-Protocol api-key.<key>
  - gRPC metadata x-token or authorization
  header: x-api-key
  in: header
  name: serviceKey
  note: 'Prefer a header: path and query forms leak into logs and referers. Rotation stops the old key at once.'
  prefix: c_serv_
  scopes:
  - rpc
  - ws
  - grpc
  - quote
  - das
  type: apiKey
- access_levels:
  - full control
  - read only
  applies_to: carbium.sh account API
  name: accountApiKey
  note: cannot buy or upgrade a plan, pay by card or cancel; answers carry x-api-key-expires
  prefix: c_acct_
  scheme: bearer
  scopes:
  - keys:read
  - keys:write
  - webhooks:read
  - usage:read
  - account:read
  - modules:write
  type: http
- applies_to: carbium.sh account API
  name: session
  note: session token from POST /v1/auth/wallet (Solana wallet signature) or POST /v1/login/pin/verify (e-mailed code)
  scheme: bearer
  type: http
slug: carbium-sh-authentication
source_filename: carbium-sh-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://carbium.sh/docs/auth\n- https://carbium.sh/docs/account-api-keys\n- openapi/carbium-sh-account-api-openapi.yml\ndocs: https://carbium.sh/docs/auth\nsummary:\n  types:\n  - apiKey\n  - http\nschemes:\n- name: serviceKey\n  type: apiKey\n  in: header\n  header: x-api-key\n  prefix: c_serv_\n  applies_to: services.carbium.sh (RPC, DAS, WebSocket, quote, Carbon Stream)\n  carriers:\n  - x-api-key header\n  - 'Authorization: Bearer'\n  - URL path segment /<key>\n  - ?api-key= query param\n  - x-token header\n  - WebSocket Sec-WebSocket-Protocol api-key.<key>\n  - gRPC metadata x-token or authorization\n  scopes:\n  - rpc\n  - ws\n  - grpc\n  - quote\n  - das\n  note: 'Prefer a header: path and query forms leak into logs and referers. Rotation stops the old key at once.'\n- name: accountApiKey\n  type: http\n  scheme: bearer\n  prefix: c_acct_\n  applies_to: carbium.sh account API\n  access_levels:\n  - full control\n\
  \  - read only\n  scopes:\n  - keys:read\n  - keys:write\n  - webhooks:read\n  - usage:read\n  - account:read\n  - modules:write\n  note: cannot buy or upgrade a plan, pay by card or cancel; answers carry x-api-key-expires\n- name: session\n  type: http\n  scheme: bearer\n  applies_to: carbium.sh account API\n  note: session token from POST /v1/auth/wallet (Solana wallet signature) or POST /v1/login/pin/verify (e-mailed code)\nunauthenticated:\n  methods:\n  - quote\n  - swap\n  - prices\n  - health\n  - getHealth\n  - getVersion\n  - getSlot\n  - getBlockHeight\n  - getEpochInfo\n  - getLatestBlockhash\n  - isBlockhashValid\n  - getGenesisHash\n  limit_text: 30 calls a minute per IP address (an IPv6 /56 counts as one)\n"
source_yaml_url: https://artifacts.apis.io/carbium-sh/authentication/carbium-sh-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Blockchain
- Solana
- JSON-RPC
- Web3
- Cryptocurrency
- WebSocket
- gRPC
- Webhook
- Developer Tools
- Infrastructure
---
