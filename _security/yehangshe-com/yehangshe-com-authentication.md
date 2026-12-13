---
anonymous_access: false
api_key_in: []
api_specs:
- filename: yehangshe-com-congress-api-openapi.yml
  format: yaml
  label: Nightwatch Congress API
  slug: yehangshe-com-congress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yehangshe-com/openapi/yehangshe-com-congress-api-openapi.yml
- filename: yehangshe-com-darkpool-api-openapi.yml
  format: yaml
  label: Nightwatch Darkpool API
  slug: yehangshe-com-darkpool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yehangshe-com/openapi/yehangshe-com-darkpool-api-openapi.yml
- filename: yehangshe-com-derived-api-openapi.yml
  format: yaml
  label: Nightwatch Derived API
  slug: yehangshe-com-derived-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yehangshe-com/openapi/yehangshe-com-derived-api-openapi.yml
- filename: yehangshe-com-discover-api-openapi.yml
  format: yaml
  label: Nightwatch Discover API
  slug: yehangshe-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yehangshe-com/openapi/yehangshe-com-discover-api-openapi.yml
- filename: yehangshe-com-flow-api-openapi.yml
  format: yaml
  label: Nightwatch Flow API
  slug: yehangshe-com-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yehangshe-com/openapi/yehangshe-com-flow-api-openapi.yml
- filename: yehangshe-com-fundamentals-api-openapi.yml
  format: yaml
  label: Nightwatch Fundamentals API
  slug: yehangshe-com-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yehangshe-com/openapi/yehangshe-com-fundamentals-api-openapi.yml
- filename: yehangshe-com-health-api-openapi.yml
  format: yaml
  label: Nightwatch Health API
  slug: yehangshe-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yehangshe-com/openapi/yehangshe-com-health-api-openapi.yml
- filename: yehangshe-com-insider-api-openapi.yml
  format: yaml
  label: Nightwatch Insider API
  slug: yehangshe-com-insider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yehangshe-com/openapi/yehangshe-com-insider-api-openapi.yml
- filename: yehangshe-com-institutions-api-openapi.yml
  format: yaml
  label: Nightwatch Institutions API
  slug: yehangshe-com-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yehangshe-com/openapi/yehangshe-com-institutions-api-openapi.yml
- filename: yehangshe-com-macro-api-openapi.yml
  format: yaml
  label: Nightwatch Macro API
  slug: yehangshe-com-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yehangshe-com/openapi/yehangshe-com-macro-api-openapi.yml
- filename: yehangshe-com-market-api-openapi.yml
  format: yaml
  label: Nightwatch Market API
  slug: yehangshe-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yehangshe-com/openapi/yehangshe-com-market-api-openapi.yml
- filename: yehangshe-com-openapi-json-api-openapi.yml
  format: yaml
  label: Nightwatch Openapi.json API
  slug: yehangshe-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yehangshe-com/openapi/yehangshe-com-openapi-json-api-openapi.yml
- filename: yehangshe-com-options-api-openapi.yml
  format: yaml
  label: Nightwatch Options API
  slug: yehangshe-com-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yehangshe-com/openapi/yehangshe-com-options-api-openapi.yml
- filename: yehangshe-com-shorts-api-openapi.yml
  format: yaml
  label: Nightwatch Shorts API
  slug: yehangshe-com-shorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yehangshe-com/openapi/yehangshe-com-shorts-api-openapi.yml
- filename: yehangshe-com-stocks-api-openapi.yml
  format: yaml
  label: Nightwatch Stocks API
  slug: yehangshe-com-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yehangshe-com/openapi/yehangshe-com-stocks-api-openapi.yml
- filename: yehangshe-com-stream-api-openapi.yml
  format: yaml
  label: Nightwatch Stream API
  slug: yehangshe-com-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yehangshe-com/openapi/yehangshe-com-stream-api-openapi.yml
- filename: yehangshe-com-volatility-api-openapi.yml
  format: yaml
  label: Nightwatch Volatility API
  slug: yehangshe-com-volatility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yehangshe-com/openapi/yehangshe-com-volatility-api-openapi.yml
auth_types: []
description: All /v1/* endpoints (except health and openapi.json) use Bearer authentication.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nightwatch Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nightwatch declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Nightwatch
provider_slug: yehangshe-com
scheme_count: 1
schemes:
- evidence: '所有 `/v1/*` 端点（除 `health` 与 `openapi.json` 外）使用 Bearer 鉴权：


    ```

    Authorization: Bearer REDACTED_STRIPE_KEY

    ```'
  header: Authorization
  how_to_obtain: Generate an API Key in the account page under “API 访问”. The key is prefixed with `sk_live_` and is shown only once at creation.
  location: header
  name: Bearer
  type: http-bearer
slug: yehangshe-com-authentication
source_filename: yehangshe-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.yehangshe.com/api/authentication.md
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.yehangshe.com/api/authentication.md\nsources:\n- https://docs.yehangshe.com/api/authentication.md\n- https://docs.yehangshe.com/api-reference/exchange-the-api-key-for-a-10-minute-websocket-stream-token-pro+;-consumes-no-quota.md\n- https://docs.yehangshe.com/api/authentication\n- https://docs.yehangshe.com/api-reference/exchange-the-api-key-for-a-10-minute-websocket-stream-token-pro+;-consumes-no-quota\ndescription: All /v1/* endpoints (except health and openapi.json) use Bearer authentication.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: '所有 `/v1/*` 端点（除 `health` 与 `openapi.json` 外）使用 Bearer 鉴权：\n\n\n    ```\n\n    Authorization: Bearer REDACTED_STRIPE_KEY\n\n    ```'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API Key in the account page under “API 访问”. The key is prefixed with `sk_live_` and is shown only once at creation.\n\
  docs: https://docs.yehangshe.com/api/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/yehangshe-com/authentication/yehangshe-com-authentication.yml
summary_line: 1 scheme
tags:
- Finance
- Options
- Market Data
- Artificial Intelligence
- Community
---
