---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: ip-api-io-advanced-email-validation-api-api-openapi.yml
  format: yaml
  label: IP-API.io Advanced Email Validation API
  slug: ip-api-io-advanced-email-validation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-advanced-email-validation-api-api-openapi.yml
- filename: ip-api-io-asn-api-openapi.yml
  format: yaml
  label: IP-API.io Asn API
  slug: ip-api-io-asn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-asn-api-openapi.yml
- filename: ip-api-io-asn-lookup-api-api-openapi.yml
  format: yaml
  label: IP-API.io ASN Lookup API
  slug: ip-api-io-asn-lookup-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-asn-lookup-api-api-openapi.yml
- filename: ip-api-io-dns-lookup-api-api-openapi.yml
  format: yaml
  label: IP-API.io DNS Lookup API
  slug: ip-api-io-dns-lookup-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-dns-lookup-api-api-openapi.yml
- filename: ip-api-io-domain-analysis-api-openapi.yml
  format: yaml
  label: IP-API.io Domain Analysis API
  slug: ip-api-io-domain-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-domain-analysis-api-openapi.yml
- filename: ip-api-io-email-api-openapi.yml
  format: yaml
  label: IP-API.io Email API
  slug: ip-api-io-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-email-api-openapi.yml
- filename: ip-api-io-email-validation-api-api-openapi.yml
  format: yaml
  label: IP-API.io Email Validation API
  slug: ip-api-io-email-validation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-email-validation-api-api-openapi.yml
- filename: ip-api-io-ip-api-openapi.yml
  format: yaml
  label: IP-API.io Ip API
  slug: ip-api-io-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-ip-api-openapi.yml
- filename: ip-api-io-ip-geolocation-security-api-api-openapi.yml
  format: yaml
  label: IP-API.io IP Geolocation & Security API
  slug: ip-api-io-ip-geolocation-security-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-ip-geolocation-security-api-api-openapi.yml
- filename: ip-api-io-ip-reputation-api-api-openapi.yml
  format: yaml
  label: IP-API.io IP Reputation API
  slug: ip-api-io-ip-reputation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-ip-reputation-api-api-openapi.yml
- filename: ip-api-io-rate-limit-information-api-api-openapi.yml
  format: yaml
  label: IP-API.io Rate Limit Information API
  slug: ip-api-io-rate-limit-information-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-rate-limit-information-api-api-openapi.yml
- filename: ip-api-io-risk-score-api-api-openapi.yml
  format: yaml
  label: IP-API.io Risk Score API
  slug: ip-api-io-risk-score-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-risk-score-api-api-openapi.yml
- filename: ip-api-io-risk-score-api-openapi.yml
  format: yaml
  label: IP-API.io Risk Score API
  slug: ip-api-io-risk-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-risk-score-api-openapi.yml
- filename: ip-api-io-tor-detection-api-api-openapi.yml
  format: yaml
  label: IP-API.io Tor Detection API
  slug: ip-api-io-tor-detection-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-tor-detection-api-api-openapi.yml
- filename: ip-api-io-usage-api-openapi.yml
  format: yaml
  label: IP-API.io Usage API
  slug: ip-api-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-usage-api-openapi.yml
- filename: ip-api-io-usage-statistics-api-openapi.yml
  format: yaml
  label: IP-API.io Usage Statistics API
  slug: ip-api-io-usage-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-api-io/openapi/ip-api-io-usage-statistics-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: IP-API.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: IP-API.io secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: IP-API.io
provider_slug: ip-api-io
scheme_count: 1
schemes:
- description: API key (free key generated on signup at https://ip-api.io)
  in: query
  name: ApiKeyAuth
  parameter: api_key
  sources:
  - openapi/ip-api-io-openapi.json
  type: apiKey
slug: ip-api-io-authentication
source_filename: ip-api-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/ip-api-io-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - query\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: query\n  parameter: api_key\n  description: API key (free key generated on signup at https://ip-api.io)\n  sources:\n  - openapi/ip-api-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/ip-api-io/authentication/ip-api-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- IP Geolocation
- VPN Detection
- Email Verification
- Security
---
