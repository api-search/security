---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trustgate-live-bulk-jobs-api-openapi.yml
  format: yaml
  label: Trustgate Bulk jobs API
  slug: trustgate-live-bulk-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustgate-live/openapi/trustgate-live-bulk-jobs-api-openapi.yml
- filename: trustgate-live-checks-api-openapi.yml
  format: yaml
  label: Trustgate Checks API
  slug: trustgate-live-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustgate-live/openapi/trustgate-live-checks-api-openapi.yml
- filename: trustgate-live-devices-api-openapi.yml
  format: yaml
  label: Trustgate Devices API
  slug: trustgate-live-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustgate-live/openapi/trustgate-live-devices-api-openapi.yml
- filename: trustgate-live-feedback-api-openapi.yml
  format: yaml
  label: Trustgate Feedback API
  slug: trustgate-live-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustgate-live/openapi/trustgate-live-feedback-api-openapi.yml
- filename: trustgate-live-links-api-openapi.yml
  format: yaml
  label: Trustgate Links API
  slug: trustgate-live-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustgate-live/openapi/trustgate-live-links-api-openapi.yml
- filename: trustgate-live-rules-and-lists-api-openapi.yml
  format: yaml
  label: Trustgate Rules and lists API
  slug: trustgate-live-rules-and-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustgate-live/openapi/trustgate-live-rules-and-lists-api-openapi.yml
- filename: trustgate-live-tuning-api-openapi.yml
  format: yaml
  label: Trustgate Tuning API
  slug: trustgate-live-tuning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustgate-live/openapi/trustgate-live-tuning-api-openapi.yml
- filename: trustgate-live-watchlist-api-openapi.yml
  format: yaml
  label: Trustgate Watchlist API
  slug: trustgate-live-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustgate-live/openapi/trustgate-live-watchlist-api-openapi.yml
auth_types: []
description: Authentication is performed by providing an API key either as a path parameter or in the X‑Key header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Trustgate Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trustgate declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Trustgate
provider_slug: trustgate-live
scheme_count: 2
schemes:
- evidence: Auth key in the path, or X-Key header
  header: X-Key
  location: header
  name: X-Key
  type: apiKey
- evidence: Auth key in the path, or X-Key header
  location: path
  name: path
  type: apiKey
slug: trustgate-live-authentication
source_filename: trustgate-live-authentication.yml
source_heading: Authentication Profile
source_url: https://trustgate.live/proxy-vpn-detection-api
source_yaml: "generated: '2026-12-12'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://trustgate.live/proxy-vpn-detection-api\nsources:\n- https://trustgate.live/proxy-vpn-detection-api\n- https://trustgate.live/phone-validation-api\ndescription: Authentication is performed by providing an API key either as a path parameter or in the X‑Key header.\nschemes:\n- type: apiKey\n  name: X-Key\n  evidence: Auth key in the path, or X-Key header\n  location: header\n  header: X-Key\n- type: apiKey\n  name: path\n  evidence: Auth key in the path, or X-Key header\n  location: path\nnote: Create a free account and copy an API key.\ndocs: https://trustgate.live/proxy-vpn-detection-api\n"
source_yaml_url: https://artifacts.apis.io/trustgate-live/authentication/trustgate-live-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Fraud Prevention
- Scoring
- Security
---
