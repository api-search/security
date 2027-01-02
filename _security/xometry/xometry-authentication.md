---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xometry-jobs-api-openapi.yml
  format: yaml
  label: Xometry API
  slug: xometry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-jobs-api-openapi.yml
- filename: xometry-job-media-api-openapi.yml
  format: yaml
  label: Xometry Job Media API
  slug: xometry-job-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-job-media-api-openapi.yml
- filename: xometry-line-items-api-openapi.yml
  format: yaml
  label: Xometry Line Items API
  slug: xometry-line-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-line-items-api-openapi.yml
- filename: xometry-offer-media-api-openapi.yml
  format: yaml
  label: Xometry Offer Media API
  slug: xometry-offer-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-offer-media-api-openapi.yml
- filename: xometry-offers-api-openapi.yml
  format: yaml
  label: Xometry Offers API
  slug: xometry-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-offers-api-openapi.yml
- filename: xometry-webhook-events-api-openapi.yml
  format: yaml
  label: Xometry Webhook Events API
  slug: xometry-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-webhook-events-api-openapi.yml
- filename: xometry-webhooks-api-openapi.yml
  format: yaml
  label: Xometry Webhooks API
  slug: xometry-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-webhooks-api-openapi.yml
auth_types: []
description: Xometry uses an API key passed in a request header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Xometry Authentication
name_suffix: Authentication
oauth_flows: []
overview: Xometry declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Xometry
provider_slug: xometry
scheme_count: 1
schemes:
- evidence: Credentials Get API Key Header
  header: X-API-Key
  location: header
  name: apiKeyAuth
  type: apiKey
slug: xometry-authentication
source_filename: xometry-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.xometry.com/reference/authentication.md
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.xometry.com/reference/authentication.md\nsources:\n- https://developer.xometry.com/reference/authentication.md\n- https://developer.xometry.com/reference/authentication\n- https://developer.xometry.com/docs/getting-started.md\n- https://developer.xometry.com/reference/getting-started-with-your-api\ndescription: Xometry uses an API key passed in a request header.\nschemes:\n- type: apiKey\n  name: apiKeyAuth\n  evidence: Credentials Get API Key Header\n  location: header\n  header: X-API-Key\ndocs: https://developer.xometry.com/reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/xometry/authentication/xometry-authentication.yml
summary_line: 1 scheme
tags:
- Manufacturing
- CNC Machining
- 3D Printing
- Injection Molding
- Supply Chain
- Digital Marketplace
- Prototyping
- Production Parts
---
