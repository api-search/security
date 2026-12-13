---
anonymous_access: false
api_key_in: []
api_specs:
- filename: walletpassbuilder-com-activity-api-openapi.yml
  format: yaml
  label: WalletPassBuilder Activity API
  slug: walletpassbuilder-com-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletpassbuilder-com/openapi/walletpassbuilder-com-activity-api-openapi.yml
- filename: walletpassbuilder-com-credits-api-openapi.yml
  format: yaml
  label: WalletPassBuilder Credits API
  slug: walletpassbuilder-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletpassbuilder-com/openapi/walletpassbuilder-com-credits-api-openapi.yml
- filename: walletpassbuilder-com-events-api-openapi.yml
  format: yaml
  label: WalletPassBuilder Events API
  slug: walletpassbuilder-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletpassbuilder-com/openapi/walletpassbuilder-com-events-api-openapi.yml
- filename: walletpassbuilder-com-loyalty-api-openapi.yml
  format: yaml
  label: WalletPassBuilder Loyalty API
  slug: walletpassbuilder-com-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletpassbuilder-com/openapi/walletpassbuilder-com-loyalty-api-openapi.yml
- filename: walletpassbuilder-com-me-api-openapi.yml
  format: yaml
  label: WalletPassBuilder Me API
  slug: walletpassbuilder-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletpassbuilder-com/openapi/walletpassbuilder-com-me-api-openapi.yml
- filename: walletpassbuilder-com-notifications-api-openapi.yml
  format: yaml
  label: WalletPassBuilder Notifications API
  slug: walletpassbuilder-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletpassbuilder-com/openapi/walletpassbuilder-com-notifications-api-openapi.yml
- filename: walletpassbuilder-com-passes-api-openapi.yml
  format: yaml
  label: WalletPassBuilder Passes API
  slug: walletpassbuilder-com-passes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletpassbuilder-com/openapi/walletpassbuilder-com-passes-api-openapi.yml
- filename: walletpassbuilder-com-places-api-openapi.yml
  format: yaml
  label: WalletPassBuilder Places API
  slug: walletpassbuilder-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletpassbuilder-com/openapi/walletpassbuilder-com-places-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: WalletPassBuilder Authentication
name_suffix: Authentication
oauth_flows: []
overview: WalletPassBuilder secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: WalletPassBuilder
provider_slug: walletpassbuilder-com
scheme_count: 1
schemes:
- bearerFormat: wpb_live_<key>
  description: The account's API key (generate one at /api-keys), or an OAuth access token from an app the account connected, such as Zapier.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/walletpassbuilder-com-openapi.yaml
  type: http
slug: walletpassbuilder-com-authentication
source_filename: walletpassbuilder-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/walletpassbuilder-com-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: wpb_live_<key>\n  description: The account's API key (generate one at /api-keys), or an OAuth access token from\n    an app the account connected, such as Zapier.\n  sources:\n  - openapi/walletpassbuilder-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/walletpassbuilder-com/authentication/walletpassbuilder-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Wallet Passes
- Loyalty
- Membership
- Coupons
- Gift Cards
- Event Tickets
- Digital Cards
---
