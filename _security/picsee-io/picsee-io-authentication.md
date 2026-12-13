---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: picsee-io-analytics-api-openapi.yml
  format: yaml
  label: PicSee Inc. Analytics API
  slug: picsee-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picsee-io/openapi/picsee-io-analytics-api-openapi.yml
- filename: picsee-io-authorized-security-partners-only-api-openapi.yml
  format: yaml
  label: PicSee Inc. Authorized Security Partners Only API
  slug: picsee-io-authorized-security-partners-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picsee-io/openapi/picsee-io-authorized-security-partners-only-api-openapi.yml
- filename: picsee-io-my-account-api-openapi.yml
  format: yaml
  label: PicSee Inc. My Account API
  slug: picsee-io-my-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picsee-io/openapi/picsee-io-my-account-api-openapi.yml
- filename: picsee-io-short-links-api-openapi.yml
  format: yaml
  label: PicSee Inc. Short Links API
  slug: picsee-io-short-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picsee-io/openapi/picsee-io-short-links-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: PicSee Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: PicSee Inc. secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PicSee Inc.
provider_slug: picsee-io
scheme_count: 3
schemes:
- description: 'Use the same token as X-API-Key. Example: ?access_token=YOUR_TOKEN'
  in: query
  name: access_token
  parameter: access_token
  sources:
  - openapi/picsee-io-openapi.yml
  type: apiKey
- description: 'Use the same token as access_token, but sent via header. Example: X-API-Key: YOUR_TOKEN'
  in: header
  name: X-API-Key
  parameter: X-API-Key
  sources:
  - openapi/picsee-io-openapi.yml
  type: apiKey
- description: 'Use the same token, but with the ''Bearer '' prefix. Example: Authorization: Bearer YOUR_TOKEN'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/picsee-io-openapi.yml
  type: http
slug: picsee-io-authentication
source_filename: picsee-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/picsee-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: access_token\n  type: apiKey\n  in: query\n  parameter: access_token\n  description: 'Use the same token as X-API-Key. Example: ?access_token=YOUR_TOKEN'\n  sources:\n  - openapi/picsee-io-openapi.yml\n- name: X-API-Key\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'Use the same token as access_token, but sent via header. Example: X-API-Key:\n    YOUR_TOKEN'\n  sources:\n  - openapi/picsee-io-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'Use the same token, but with the ''Bearer '' prefix. Example: Authorization:\n    Bearer YOUR_TOKEN'\n  sources:\n  - openapi/picsee-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/picsee-io/authentication/picsee-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- URL Shorteners
- Analytics
- QR Codes
- Bulk
---
