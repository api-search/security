---
anonymous_access: false
api_key_in: []
api_specs:
- filename: perry-weather-openapi-generated.yml
  format: yaml
  label: Perry Weather API
  slug: perry-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perry-weather/openapi/_ae-authored/perry-weather-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Perry Weather Authentication
name_suffix: Authentication
oauth_flows: []
overview: Perry Weather declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Perry Weather
provider_slug: perry-weather
scheme_count: 2
schemes:
- evidence: The Perry Weather API uses API keys to authenticate requests. Every call to the API must include a valid key in the `x-api-key` header so the server can identify your organization and enforce access controls.
  header: x-api-key
  how_to_obtain: Admins create API keys in the Perry Weather dashboard under Integrations > Perry Weather APIs → API Keys tab.
  location: header
  name: API Key
  type: apiKey
- evidence: Perry Weather cryptographically signs requests sent to you using HMAC‑SHA256.
  header: x-pw-signature
  how_to_obtain: Use your existing Perry Weather API Key as the HMAC secret to generate the signature.
  location: header
  name: HMAC‑SHA256
  type: hmac
slug: perry-weather-authentication
source_filename: perry-weather-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.perryweather.com/guides/perryweather-api/authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.perryweather.com/guides/perryweather-api/authentication.md\nsources:\n- https://developers.perryweather.com/guides/perryweather-api/authentication.md\n- https://developers.perryweather.com/guides/webhooks/webhooks-legacy.md\ndescription: Authentication\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: The Perry Weather API uses API keys to authenticate requests. Every call to the API must include a valid key in the `x-api-key` header\n    so the server can identify your organization and enforce access controls.\n  location: header\n  header: x-api-key\n  how_to_obtain: Admins create API keys in the Perry Weather dashboard under Integrations > Perry Weather APIs → API Keys tab.\n- type: hmac\n  name: HMAC‑SHA256\n  evidence: Perry Weather cryptographically signs requests sent to you using HMAC‑SHA256.\n  location: header\n  header: x-pw-signature\n  how_to_obtain:\
  \ Use your existing Perry Weather API Key as the HMAC secret to generate the signature.\ndocs: https://developers.perryweather.com/guides/perryweather-api/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/perry-weather/authentication/perry-weather-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Weather
- Monitoring
- Alerting
- IoT
---
