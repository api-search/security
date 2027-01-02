---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sellraze-account-api-openapi.yml
  format: yaml
  label: SellRaze Account API
  slug: sellraze-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-account-api-openapi.yml
- filename: sellraze-analysis-api-openapi.yml
  format: yaml
  label: SellRaze Analysis API
  slug: sellraze-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-analysis-api-openapi.yml
- filename: sellraze-api-keys-api-openapi.yml
  format: yaml
  label: SellRaze API keys API
  slug: sellraze-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-api-keys-api-openapi.yml
- filename: sellraze-billing-api-openapi.yml
  format: yaml
  label: SellRaze Billing API
  slug: sellraze-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-billing-api-openapi.yml
- filename: sellraze-credits-api-openapi.yml
  format: yaml
  label: SellRaze Credits API
  slug: sellraze-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-credits-api-openapi.yml
- filename: sellraze-platform-api-openapi.yml
  format: yaml
  label: SellRaze Platform API
  slug: sellraze-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-platform-api-openapi.yml
- filename: sellraze-usage-api-openapi.yml
  format: yaml
  label: SellRaze Usage API
  slug: sellraze-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-usage-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SellRaze Authentication
name_suffix: Authentication
oauth_flows: []
overview: SellRaze secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SellRaze
provider_slug: sellraze
scheme_count: 2
schemes:
- bearerFormat: sr_live_ API key
  description: An active Platform API key. Billable requests are attributed to its owning account and key.
  name: platformAPIKey
  scheme: bearer
  sources:
  - openapi/sellraze-openapi.yml
  - https://platform.sellraze.com/docs/authentication
  type: http
  use: Server integrations (Analyze). Keys are created and revoked in the API keys dashboard; the full secret is shown once at creation and cannot be retrieved later.
- bearerFormat: Firebase ID token
  description: ID token from the dedicated sellraze-platform Firebase project. Billable requests are attributed directly to the verified account; no API key is required.
  name: platformFirebase
  scheme: bearer
  sources:
  - openapi/sellraze-openapi.yml
  - https://platform.sellraze.com/docs/authentication
  type: http
  use: Dashboard account, key and billing operations and the playground use the signed-in platform session (Google, GitHub or an email sign-in link), separate from the SellRaze mobile app account system.
slug: sellraze-authentication
source_filename: sellraze-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://platform.sellraze.com/docs/authentication\ndocs: https://platform.sellraze.com/docs/authentication\nderived_from: openapi/sellraze-openapi.yml\nsummary:\n  types:\n  - http\n  key_prefix: sr_live_\n  header: 'Authorization: Bearer YOUR_API_KEY'\nschemes:\n- name: platformAPIKey\n  type: http\n  scheme: bearer\n  bearerFormat: sr_live_ API key\n  description: An active Platform API key. Billable requests are attributed to its owning account and key.\n  use: Server integrations (Analyze). Keys are created and revoked in the API keys dashboard; the full secret is shown once at creation and cannot be retrieved later.\n  sources:\n  - openapi/sellraze-openapi.yml\n  - https://platform.sellraze.com/docs/authentication\n- name: platformFirebase\n  type: http\n  scheme: bearer\n  bearerFormat: Firebase ID token\n  description: ID token from the dedicated sellraze-platform Firebase project. Billable requests are attributed directly\
  \ to the verified account; no API key is required.\n  use: Dashboard account, key and billing operations and the playground use the signed-in platform session (Google, GitHub or an email sign-in link), separate from the SellRaze mobile app account system.\n  sources:\n  - openapi/sellraze-openapi.yml\n  - https://platform.sellraze.com/docs/authentication\nkey_management:\n  rotation: Create a new key, update your application's secret, and verify your integration before revoking the old key.\n  revocation: Revoking a key prevents it from authorizing new requests. Historical key metadata remains available.\n  shared_balance: All keys on an account draw from the same credit balance.\n  storage: Do not embed API keys in a website, mobile application, public repository, or client-side environment variable. Send requests from your server.\nerrors:\n- {status: 401, code: unauthorized, when: 'An absent, invalid, or revoked credential'}\n- {status: 403, code: account_ineligible, when: an account\
  \ that cannot run analysis}\n"
source_yaml_url: https://artifacts.apis.io/sellraze/authentication/sellraze-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Reselling
- E-Commerce
- Marketplace
- Crosslisting
- Product Recognition
- Pricing
- Computer Vision
- Artificial Intelligence
---
