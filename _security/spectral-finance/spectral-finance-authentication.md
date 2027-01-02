---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: spectral-finance-consumption-chat-completions-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Consumption: Chat Completions API'
  slug: spectral-finance-consumption-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-consumption-chat-completions-api-openapi.yml
- filename: spectral-finance-consumption-messages-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Consumption: Messages API'
  slug: spectral-finance-consumption-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-consumption-messages-api-openapi.yml
- filename: spectral-finance-consumption-models-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Consumption: Models API'
  slug: spectral-finance-consumption-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-consumption-models-api-openapi.yml
- filename: spectral-finance-consumption-responses-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Consumption: Responses API'
  slug: spectral-finance-consumption-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-consumption-responses-api-openapi.yml
- filename: spectral-finance-consumption-usage-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Consumption: Usage API'
  slug: spectral-finance-consumption-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-consumption-usage-api-openapi.yml
- filename: spectral-finance-platform-credentials-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Platform: Credentials API'
  slug: spectral-finance-platform-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-platform-credentials-api-openapi.yml
- filename: spectral-finance-platform-oauth-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Platform: OAuth API'
  slug: spectral-finance-platform-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-platform-oauth-api-openapi.yml
- filename: spectral-finance-trading-accounts-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Accounts API'
  slug: spectral-finance-trading-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-accounts-api-openapi.yml
- filename: spectral-finance-trading-instruments-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Instruments API'
  slug: spectral-finance-trading-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-instruments-api-openapi.yml
- filename: spectral-finance-trading-markets-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Markets API'
  slug: spectral-finance-trading-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-markets-api-openapi.yml
- filename: spectral-finance-trading-orders-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Orders API'
  slug: spectral-finance-trading-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-orders-api-openapi.yml
- filename: spectral-finance-trading-trades-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Trades API'
  slug: spectral-finance-trading-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-trades-api-openapi.yml
- filename: spectral-finance-trading-transfers-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Transfers API'
  slug: spectral-finance-trading-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-transfers-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Spectral Labs Authentication
name_suffix: Authentication
oauth_flows:
- x-deviceAuthorization
overview: Spectral Labs secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the x-deviceAuthorization flow(s).
provider_name: Spectral Labs
provider_slug: spectral-finance
scheme_count: 3
schemes:
- description: 'Bearer token authentication using your API key.


    Include your API key in the Authorization header:

    ```

    Authorization: Bearer YOUR_API_KEY

    ```


    Generate API keys from your [Grid Dashboard](https://app.thegrid.ai/profile/api-keys).'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/spectral-finance-the-grid-openapi.yml
  type: http
- description: 'Ed25519 signature authentication. **All three headers are required** for every request:


    | Header | Description |

    |--------|-------------|

    | `x-thegrid-signature` | Base64-encoded Ed25519 signature of `{timestamp}{METHOD}{path}{body}`

    | `x-thegrid-timestamp` | Unix timestamp in seconds (must be within 30 seconds of server time) |

    | `x-thegrid-fingerprint` | SHA256 hash of your public key (Base64-e'
  in: header
  name: signatureAuth
  parameter: x-thegrid-signature
  sources:
  - openapi/spectral-finance-the-grid-openapi.yml
  type: apiKey
- description: 'OAuth 2.0 access token for the Platform API, obtained with the device authorization grant ([RFC 8628](https://www.rfc-editor.org/rfc/rfc8628)).


    Send it as `Authorization: Bearer grid_at_...`. Access tokens last about an hour; refresh with `grant_type=refresh_token`. Revoke either token type at `POST /oauth/revoke` ([RFC 7009](https://www.rfc-editor.org/rfc/rfc7009)).


    Scopes are named and least-p'
  flows:
  - flow: x-deviceAuthorization
    scopes: 7
    tokenUrl: https://platform.api.thegrid.ai/v1/oauth/token
  name: oauth2
  sources:
  - openapi/spectral-finance-the-grid-openapi.yml
  type: oauth2
slug: spectral-finance-authentication
source_filename: spectral-finance-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://thegrid.ai/docs/api-reference/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - x-deviceAuthorization\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Bearer token authentication using your API key.\n\n\n    Include your API key in the Authorization header:\n\n    ```\n\n    Authorization: Bearer YOUR_API_KEY\n\n    ```\n\n\n    Generate API keys from your [Grid Dashboard](https://app.thegrid.ai/profile/api-keys).'\n  sources:\n  - openapi/spectral-finance-the-grid-openapi.yml\n- name: signatureAuth\n  type: apiKey\n  in: header\n  parameter: x-thegrid-signature\n  description: 'Ed25519 signature authentication. **All three headers are required** for every request:\n\n\n    | Header | Description |\n\n    |--------|-------------|\n\n    | `x-thegrid-signature` | Base64-encoded Ed25519 signature of `{timestamp}{METHOD}{path}{body}`\n\
  \n    | `x-thegrid-timestamp` | Unix timestamp in seconds (must be within 30 seconds of server time) |\n\n    | `x-thegrid-fingerprint` | SHA256 hash of your public key (Base64-e'\n  sources:\n  - openapi/spectral-finance-the-grid-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: x-deviceAuthorization\n    tokenUrl: https://platform.api.thegrid.ai/v1/oauth/token\n    scopes: 7\n  description: 'OAuth 2.0 access token for the Platform API, obtained with the device authorization grant ([RFC 8628](https://www.rfc-editor.org/rfc/rfc8628)).\n\n\n    Send it as `Authorization: Bearer grid_at_...`. Access tokens last about an hour; refresh with `grant_type=refresh_token`. Revoke either token type at `POST /oauth/revoke` ([RFC 7009](https://www.rfc-editor.org/rfc/rfc7009)).\n\n\n    Scopes are named and least-p'\n  sources:\n  - openapi/spectral-finance-the-grid-openapi.yml\ndocs: https://thegrid.ai/docs/api-reference/authentication\ncredentials:\n- name: Consumption API key\n  used_with:\
  \ Consumption API (api.thegrid.ai/v1)\n  header: 'Authorization: Bearer YOUR_GRID_API_KEY (OpenAI-compatible); x-api-key for the Anthropic-compatible Messages beta'\n  env_var: THEGRID_API_KEY\n  expiry: configurable, including Never; remains active until revoked\n- name: Trading signing key (Ed25519)\n  used_with: Trading API (trading.api.thegrid.ai/v1)\n  headers:\n  - x-thegrid-signature\n  - x-thegrid-timestamp\n  - x-thegrid-fingerprint\n  signed_payload: '{timestamp}{METHOD}{path}{body}'\n  timestamp_window: within 30 seconds of server time\n- name: OAuth access token\n  prefix: grid_at_\n  refresh_token_prefix: grid_rt_\n  used_with: Platform API (platform.api.thegrid.ai/v1)\n  grant: device authorization (RFC 8628), public client_id grid-cli-public\n  lifetime: about one hour; refresh with grant_type=refresh_token\n  revocation: POST /oauth/revoke (RFC 7009)\n  note: The Consumption API does not accept OAuth access tokens; mint a consumption key with POST /api-keys.\ndiscovery:\n\
  \  authorization_server_metadata: https://thegrid.ai/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://thegrid.ai/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/spectral-finance/authentication/spectral-finance-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Artificial Intelligence
- Inference
- LLM
- Marketplace
- Trading
- OpenAI-Compatible
- MCP
- Agents
- Web3
---
