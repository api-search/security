---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: swyfft-address-api-openapi.yml
  format: yaml
  label: Swyfft Address API
  slug: swyfft-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-address-api-openapi.yml
- filename: swyfft-addresses-api-openapi.yml
  format: yaml
  label: Swyfft Addresses API
  slug: swyfft-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-addresses-api-openapi.yml
- filename: swyfft-partnerapi-api-openapi.yml
  format: yaml
  label: Swyfft Partnerapi API
  slug: swyfft-partnerapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-partnerapi-api-openapi.yml
- filename: swyfft-partnerapiv2capabilities-api-openapi.yml
  format: yaml
  label: Swyfft Partner API V2Capabilities API
  slug: swyfft-partnerapiv2capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-partnerapiv2capabilities-api-openapi.yml
- filename: swyfft-partnerapiv2quotegroups-api-openapi.yml
  format: yaml
  label: Swyfft Partner API V2Quote Groups API
  slug: swyfft-partnerapiv2quotegroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-partnerapiv2quotegroups-api-openapi.yml
- filename: swyfft-partnerapiv2status-api-openapi.yml
  format: yaml
  label: Swyfft Partner API V2Status API
  slug: swyfft-partnerapiv2status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-partnerapiv2status-api-openapi.yml
- filename: swyfft-quote-api-openapi.yml
  format: yaml
  label: Swyfft Quote API
  slug: swyfft-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-quote-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Swyfft Authentication
name_suffix: Authentication
oauth_flows: []
overview: Swyfft secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Swyfft
provider_slug: swyfft
scheme_count: 2
schemes:
- description: API key issued by Swyfft. Pass in the X-SwyfftApiKey request header. "Every request must include an X-SwyfftApiKey header. A request without it, or with an invalid key, is rejected with a 401 unauthorized error."
  environments: Keys are issued separately for Test (sandbox) and Production ("SwyfftApiKeys are different for Test and Production environments and sent separately to you.")
  failure: V1 returns HTTP 401 with {"StatusCode":1010,"Error":{"Code":1010,"Message":"Unrecognized api key."}}; V2 returns 401 with error.code "unauthorized".
  in: header
  name: partnerApiKey
  parameter: X-SwyfftApiKey
  sources:
  - openapi/swyfft-partner-api-v2-openapi.yml
  - https://api.swyfft.com/
  type: apiKey
- description: Optional credential issued to a rater/CRM intermediary platform (e.g. QuoteRush). When present and valid, it sets the request's channel; "an invalid key fails the request rather than silently downgrading. A request with no intermediary key is treated as Direct."
  in: header
  name: partnerApiIntermediaryKey
  parameter: X-SwyfftIntermediaryKey
  sources:
  - openapi/swyfft-partner-api-v2-openapi.yml
  - https://api.swyfft.com/v2
  type: apiKey
slug: swyfft-authentication
source_filename: swyfft-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.swyfft.com/v2\ndocs: https://api.swyfft.com/v2\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: partnerApiKey\n  type: apiKey\n  in: header\n  parameter: X-SwyfftApiKey\n  description: API key issued by Swyfft. Pass in the X-SwyfftApiKey request header. \"Every request must include an X-SwyfftApiKey header. A request without it, or with an invalid key, is rejected with a\n    401 unauthorized error.\"\n  environments: Keys are issued separately for Test (sandbox) and Production (\"SwyfftApiKeys are different for Test and Production environments and sent separately to you.\")\n  failure: V1 returns HTTP 401 with {\"StatusCode\":1010,\"Error\":{\"Code\":1010,\"Message\":\"Unrecognized api key.\"}}; V2 returns 401 with error.code \"unauthorized\".\n  sources:\n  - openapi/swyfft-partner-api-v2-openapi.yml\n  - https://api.swyfft.com/\n- name: partnerApiIntermediaryKey\n  type: apiKey\n\
  \  in: header\n  parameter: X-SwyfftIntermediaryKey\n  description: Optional credential issued to a rater/CRM intermediary platform (e.g. QuoteRush). When present and valid, it sets the request's channel; \"an invalid key fails the request rather than silently\n    downgrading. A request with no intermediary key is treated as Direct.\"\n  sources:\n  - openapi/swyfft-partner-api-v2-openapi.yml\n  - https://api.swyfft.com/v2\ntransport: HTTPS required; \"it replies with HTTP 403 (Forbidden) \"SSL Required\" when HTTP is used.\" (V1 docs)\nonboarding: Keys are issued by Swyfft; no self-serve signup. V1 docs state \"we are no longer accepting new partners into our API program.\"\ndocs_v1: https://api.swyfft.com/\n"
source_yaml_url: https://artifacts.apis.io/swyfft/authentication/swyfft-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Insurance
- Homeowners
- Big Data
- Analytics
- Platform
- Company
- Insurtech
- Quotes
---
