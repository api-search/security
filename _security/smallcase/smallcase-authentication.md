---
anonymous_access: false
api_key_in: []
api_specs:
- filename: smallcase-backend-api-openapi.yml
  format: yaml
  label: Smallcase Backend API
  slug: smallcase-backend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smallcase/openapi/smallcase-backend-api-openapi.yml
- filename: smallcase-engine-api-openapi.yml
  format: yaml
  label: Smallcase Engine API
  slug: smallcase-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smallcase/openapi/smallcase-engine-api-openapi.yml
- filename: smallcase-gateway-api-openapi.yml
  format: yaml
  label: Smallcase Gateway API
  slug: smallcase-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smallcase/openapi/smallcase-gateway-api-openapi.yml
- filename: smallcase-transaction-api-openapi.yml
  format: yaml
  label: Smallcase Transaction API
  slug: smallcase-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smallcase/openapi/smallcase-transaction-api-openapi.yml
auth_types: []
description: Authentication schemes for Smallcase Gateway APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Smallcase Authentication
name_suffix: Authentication
oauth_flows: []
overview: Smallcase declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Smallcase
provider_slug: smallcase
scheme_count: 2
schemes:
- evidence: Every smallcase Gateway API request should include API secret as a request header. smallcase Gateway requires the value to be keyed as x-gateway-secret.
  header: x-gateway-secret
  how_to_obtain: Provided by Smallcase when you register for API access.
  location: header
  name: API secret
  type: apiKey
- evidence: For correctly identifying the user (guest or connected), every smallcase Gateway API should include User's auth token as a request header. smallcase Gateway requires the value to be keyed as x-gateway-authtoken.
  header: x-gateway-authtoken
  how_to_obtain: Returned after the user logs in via the Smallcase Gateway (or via a virtual leprechaun token for testing).
  location: header
  name: User auth token
  type: apiKey
slug: smallcase-authentication
source_filename: smallcase-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.gateway.smallcase.com/docs/api-authentication
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.gateway.smallcase.com/docs/api-authentication\nsources:\n- https://developers.gateway.smallcase.com/docs/api-authentication\n- https://developers.gateway.smallcase.com/page/using-virtual-tokens-leprechaun-for-testing\n- https://developers.gateway.smallcase.com/page/notifications-setup-for-pending-user-actions\n- https://developers.gateway.smallcase.com/page/sip-setup-transaction-response\ndescription: Authentication schemes for Smallcase Gateway APIs\nschemes:\n- type: apiKey\n  name: API secret\n  evidence: Every smallcase Gateway API request should include API secret as a request header. smallcase Gateway requires the value to be keyed\n    as x-gateway-secret.\n  location: header\n  header: x-gateway-secret\n  how_to_obtain: Provided by Smallcase when you register for API access.\n- type: apiKey\n  name: User auth token\n  evidence: For correctly identifying\
  \ the user (guest or connected), every smallcase Gateway API should include User's auth token as a request\n    header. smallcase Gateway requires the value to be keyed as x-gateway-authtoken.\n  location: header\n  header: x-gateway-authtoken\n  how_to_obtain: Returned after the user logs in via the Smallcase Gateway (or via a virtual leprechaun token for testing).\nnote: No OAuth2 or other authentication flows are documented on the provided pages.\ndocs: https://developers.gateway.smallcase.com/docs/api-authentication\n"
source_yaml_url: https://artifacts.apis.io/smallcase/authentication/smallcase-authentication.yml
summary_line: 2 schemes
tags:
- Investment
- Model Portfolios
- Stocks
- ETFs
- Mutual Funds
- Fixed Deposits
- Financial App
---
