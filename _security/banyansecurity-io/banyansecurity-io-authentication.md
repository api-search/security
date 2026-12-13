---
anonymous_access: false
api_key_in: []
api_specs:
- filename: banyansecurity-io-access-tier-api-openapi.yml
  format: yaml
  label: Banyan Security Access Tier API
  slug: banyansecurity-io-access-tier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-access-tier-api-openapi.yml
- filename: banyansecurity-io-access-tier-group-api-openapi.yml
  format: yaml
  label: Banyan Security Access Tier Group API
  slug: banyansecurity-io-access-tier-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-access-tier-group-api-openapi.yml
- filename: banyansecurity-io-api-key-api-openapi.yml
  format: yaml
  label: Banyan Security API Key API
  slug: banyansecurity-io-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-api-key-api-openapi.yml
- filename: banyansecurity-io-audit-log-api-openapi.yml
  format: yaml
  label: Banyan Security Audit Log API
  slug: banyansecurity-io-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-audit-log-api-openapi.yml
- filename: banyansecurity-io-bundle-api-openapi.yml
  format: yaml
  label: Banyan Security Bundle API
  slug: banyansecurity-io-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-bundle-api-openapi.yml
- filename: banyansecurity-io-cloud-resource-api-openapi.yml
  format: yaml
  label: Banyan Security Cloud Resource API
  slug: banyansecurity-io-cloud-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-cloud-resource-api-openapi.yml
- filename: banyansecurity-io-cloud-resource-service-api-openapi.yml
  format: yaml
  label: Banyan Security Cloud Resource Service API
  slug: banyansecurity-io-cloud-resource-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-cloud-resource-service-api-openapi.yml
- filename: banyansecurity-io-device-api-openapi.yml
  format: yaml
  label: Banyan Security Device API
  slug: banyansecurity-io-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-device-api-openapi.yml
- filename: banyansecurity-io-enduser-api-openapi.yml
  format: yaml
  label: Banyan Security Enduser API
  slug: banyansecurity-io-enduser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-enduser-api-openapi.yml
- filename: banyansecurity-io-event-api-openapi.yml
  format: yaml
  label: Banyan Security Event API
  slug: banyansecurity-io-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-event-api-openapi.yml
- filename: banyansecurity-io-registered-service-api-openapi.yml
  format: yaml
  label: Banyan Security Registered Service API
  slug: banyansecurity-io-registered-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-registered-service-api-openapi.yml
- filename: banyansecurity-io-saasapp-api-openapi.yml
  format: yaml
  label: Banyan Security Saasapp API
  slug: banyansecurity-io-saasapp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-saasapp-api-openapi.yml
- filename: banyansecurity-io-satellite-api-openapi.yml
  format: yaml
  label: Banyan Security Satellite API
  slug: banyansecurity-io-satellite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-satellite-api-openapi.yml
- filename: banyansecurity-io-security-policy-api-openapi.yml
  format: yaml
  label: Banyan Security Security Policy API
  slug: banyansecurity-io-security-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-security-policy-api-openapi.yml
- filename: banyansecurity-io-security-role-api-openapi.yml
  format: yaml
  label: Banyan Security Security Role API
  slug: banyansecurity-io-security-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-security-role-api-openapi.yml
- filename: banyansecurity-io-service-tunnel-api-openapi.yml
  format: yaml
  label: Banyan Security Service Tunnel API
  slug: banyansecurity-io-service-tunnel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-service-tunnel-api-openapi.yml
- filename: banyansecurity-io-threat-profile-api-openapi.yml
  format: yaml
  label: Banyan Security Threat Profile API
  slug: banyansecurity-io-threat-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-threat-profile-api-openapi.yml
- filename: banyansecurity-io-trustscore-api-openapi.yml
  format: yaml
  label: Banyan Security Trustscore API
  slug: banyansecurity-io-trustscore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyansecurity-io/openapi/banyansecurity-io-trustscore-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Banyan Security Authentication
name_suffix: Authentication
oauth_flows: []
overview: Banyan Security secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Banyan Security
provider_slug: banyansecurity-io
scheme_count: 1
schemes:
- bearerFormat: JWT
  name: bearerAuthToken
  scheme: bearer
  sources:
  - openapi/swagger-banyan.yaml
  type: http
slug: banyansecurity-io-authentication
source_filename: banyansecurity-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/swagger-banyan.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuthToken\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/swagger-banyan.yaml\n"
source_yaml_url: https://artifacts.apis.io/banyansecurity-io/authentication/banyansecurity-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Security
- Zero Trust
- Software-as-a-Service
- Network Access
---
