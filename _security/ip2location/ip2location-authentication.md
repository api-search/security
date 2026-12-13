---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: ip2location-bulk-ip-geolocation-api-openapi.yml
  format: yaml
  label: IP2Location Bulk IP Geolocation API
  slug: ip2location-bulk-ip-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location/openapi/ip2location-bulk-ip-geolocation-api-openapi.yml
- filename: ip2location-domain-whois-api-openapi.yml
  format: yaml
  label: IP2Location Domain WHOIS API
  slug: ip2location-domain-whois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location/openapi/ip2location-domain-whois-api-openapi.yml
- filename: ip2location-hosted-domain-api-openapi.yml
  format: yaml
  label: IP2Location Hosted Domain API
  slug: ip2location-hosted-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location/openapi/ip2location-hosted-domain-api-openapi.yml
- filename: ip2location-ip-geolocation-api-openapi.yml
  format: yaml
  label: IP2Location IP Geolocation API
  slug: ip2location-ip-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location/openapi/ip2location-ip-geolocation-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: IP2Location Authentication
name_suffix: Authentication
oauth_flows: []
overview: IP2Location secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: IP2Location
provider_slug: ip2location
scheme_count: 2
schemes:
- description: 'API key sent as `Authorization: Bearer {YOUR_API_KEY}`. This is the recommended method because it keeps the key out of URLs, logs and browser history.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/ip2location-bulk-ip-geolocation-openapi.yml
  - openapi/ip2location-domain-whois-openapi.yml
  - openapi/ip2location-hosted-domain-openapi.yml
  - openapi/ip2location-ip-geolocation-openapi.yml
  type: http
- description: API key sent as the `key` query parameter. Supported as an alternative to the Bearer token, but less secure because the key appears in the URL.
  in: query
  name: apiKey
  parameter: key
  sources:
  - openapi/ip2location-bulk-ip-geolocation-openapi.yml
  - openapi/ip2location-domain-whois-openapi.yml
  - openapi/ip2location-hosted-domain-openapi.yml
  - openapi/ip2location-ip-geolocation-openapi.yml
  type: apiKey
slug: ip2location-authentication
source_filename: ip2location-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/ip2location-bulk-ip-geolocation-openapi.yml, openapi/ip2location-domain-whois-openapi.yml,\n  openapi/ip2location-hosted-domain-openapi.yml, openapi/ip2location-ip-geolocation-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - query\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key sent as `Authorization: Bearer {YOUR_API_KEY}`. This is the recommended\n    method because it keeps the key out of URLs, logs and browser history.'\n  sources:\n  - openapi/ip2location-bulk-ip-geolocation-openapi.yml\n  - openapi/ip2location-domain-whois-openapi.yml\n  - openapi/ip2location-hosted-domain-openapi.yml\n  - openapi/ip2location-ip-geolocation-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: query\n  parameter: key\n  description: API key sent as the `key` query parameter. Supported as an alternative to the\n    Bearer token, but less secure because the key appears\
  \ in the URL.\n  sources:\n  - openapi/ip2location-bulk-ip-geolocation-openapi.yml\n  - openapi/ip2location-domain-whois-openapi.yml\n  - openapi/ip2location-hosted-domain-openapi.yml\n  - openapi/ip2location-ip-geolocation-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/ip2location/authentication/ip2location-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- IP Geolocation
- IP Intelligence
- WHOIS
- Proxy Detection
- Public APIs
---
