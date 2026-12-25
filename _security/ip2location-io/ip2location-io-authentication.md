---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: ip2location-io-bulk-ip-geolocation-api-openapi.yml
  format: yaml
  label: IP2Location.io Bulk IP Geolocation API
  slug: ip2location-io-bulk-ip-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location-io/openapi/ip2location-io-bulk-ip-geolocation-api-openapi.yml
- filename: ip2location-io-domain-whois-api-openapi.yml
  format: yaml
  label: IP2Location.io Domain WHOIS API
  slug: ip2location-io-domain-whois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location-io/openapi/ip2location-io-domain-whois-api-openapi.yml
- filename: ip2location-io-hosted-domain-api-openapi.yml
  format: yaml
  label: IP2Location.io Hosted Domain API
  slug: ip2location-io-hosted-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location-io/openapi/ip2location-io-hosted-domain-api-openapi.yml
- filename: ip2location-io-ip-geolocation-api-openapi.yml
  format: yaml
  label: IP2Location.io IP Geolocation API
  slug: ip2location-io-ip-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip2location-io/openapi/ip2location-io-ip-geolocation-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: IP2Location.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: IP2Location.io secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: IP2Location.io
provider_slug: ip2location-io
scheme_count: 2
schemes:
- description: 'API key sent as `Authorization: Bearer {YOUR_API_KEY}`. This is the recommended method because it keeps the key out of URLs, logs and browser history.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/ip2location-io-openapi.yml
  type: http
- description: API key sent as the `key` query parameter. Supported as an alternative to the Bearer token, but less secure because the key appears in the URL.
  in: query
  name: apiKey
  parameter: key
  sources:
  - openapi/ip2location-io-openapi.yml
  type: apiKey
slug: ip2location-io-authentication
source_filename: ip2location-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.ip2location.io/ip2location-documentation\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - query\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key sent as `Authorization: Bearer {YOUR_API_KEY}`. This is the recommended method\n    because it keeps the key out of URLs, logs and browser history.'\n  sources:\n  - openapi/ip2location-io-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: query\n  parameter: key\n  description: API key sent as the `key` query parameter. Supported as an alternative to the Bearer token,\n    but less secure because the key appears in the URL.\n  sources:\n  - openapi/ip2location-io-openapi.yml\ndocs: https://www.ip2location.io/ip2location-documentation\nderived_from: openapi/ip2location-io-openapi.yml\nnotes:\n- 'Recommended authentication: Authorization: Bearer YOUR_API_KEY. Alternative: key=YOUR_API_KEY in the\n  query string (llms-full.txt).'\n\
  - Single IP geolocation also allows anonymous (keyless) access, up to 1,000 queries per day per requesting\n  IP. Domain WHOIS and Hosted Domain require a key, including on the Free plan. Bulk requires a paid plan.\n- No OAuth is documented. API keys come from the account dashboard after sign-up.\nanonymous_access:\n  supported: true\n  operations:\n  - ipGeolocation\n  limit: 1,000 queries per day\n"
source_yaml_url: https://artifacts.apis.io/ip2location-io/authentication/ip2location-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- IP Geolocation
- IP Intelligence
- Proxy Detection
- Fraud Prevention
- WHOIS
- Domains
- Cybersecurity
---
