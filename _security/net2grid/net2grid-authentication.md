---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: net2grid-account-api-openapi.yml
  format: yaml
  label: Net2grid Account API
  slug: net2grid-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-account-api-openapi.yml
- filename: net2grid-account-status-api-openapi.yml
  format: yaml
  label: Net2grid Account Status API
  slug: net2grid-account-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-account-status-api-openapi.yml
- filename: net2grid-authentication-api-openapi.yml
  format: yaml
  label: Net2grid Authentication API
  slug: net2grid-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-authentication-api-openapi.yml
- filename: net2grid-billing-api-openapi.yml
  format: yaml
  label: Net2grid Billing API
  slug: net2grid-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-billing-api-openapi.yml
- filename: net2grid-deprecated-api-openapi.yml
  format: yaml
  label: Net2grid Deprecated API
  slug: net2grid-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-deprecated-api-openapi.yml
- filename: net2grid-device-management-api-openapi.yml
  format: yaml
  label: Net2grid Device Management API
  slug: net2grid-device-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-device-management-api-openapi.yml
- filename: net2grid-edge-analytics-and-alerts-api-openapi.yml
  format: yaml
  label: Net2grid Edge Analytics and Alerts API
  slug: net2grid-edge-analytics-and-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-edge-analytics-and-alerts-api-openapi.yml
- filename: net2grid-energy-insights-api-openapi.yml
  format: yaml
  label: Net2grid Energy Insights API
  slug: net2grid-energy-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-energy-insights-api-openapi.yml
- filename: net2grid-energy-measurements-api-openapi.yml
  format: yaml
  label: Net2grid Energy Measurements API
  slug: net2grid-energy-measurements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-energy-measurements-api-openapi.yml
- filename: net2grid-installation-profile-api-openapi.yml
  format: yaml
  label: Net2grid Installation Profile API
  slug: net2grid-installation-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-installation-profile-api-openapi.yml
- filename: net2grid-installations-api-openapi.yml
  format: yaml
  label: Net2grid Installations API
  slug: net2grid-installations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-installations-api-openapi.yml
- filename: net2grid-nilm-disaggregation-api-openapi.yml
  format: yaml
  label: Net2grid NILM - Disaggregation API
  slug: net2grid-nilm-disaggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-nilm-disaggregation-api-openapi.yml
- filename: net2grid-notifications-api-openapi.yml
  format: yaml
  label: Net2grid Notifications API
  slug: net2grid-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-notifications-api-openapi.yml
- filename: net2grid-recommendations-api-openapi.yml
  format: yaml
  label: Net2grid Recommendations API
  slug: net2grid-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-recommendations-api-openapi.yml
- filename: net2grid-registration-api-openapi.yml
  format: yaml
  label: Net2grid Registration API
  slug: net2grid-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-registration-api-openapi.yml
- filename: net2grid-token-api-openapi.yml
  format: yaml
  label: Net2grid Token API
  slug: net2grid-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-token-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Net2grid Authentication
name_suffix: Authentication
oauth_flows: []
overview: Net2grid secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Net2grid
provider_slug: net2grid
scheme_count: 3
schemes:
- in: header
  name: password
  parameter: password
  sources:
  - openapi/net2grid-account-management-api-openapi.yml
  type: apiKey
- bearerFormat: JWT
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/net2grid-account-management-api-openapi.yml
  - openapi/net2grid-customer-engagement-api-openapi.yml
  type: http
- in: header
  name: apiKeyAuth
  parameter: X-API-KEY
  sources:
  - openapi/net2grid-customer-engagement-api-openapi.yml
  type: apiKey
slug: net2grid-authentication
source_filename: net2grid-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/net2grid-account-management-api-openapi.yml, openapi/net2grid-customer-engagement-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: password\n  type: apiKey\n  in: header\n  parameter: password\n  sources:\n  - openapi/net2grid-account-management-api-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/net2grid-account-management-api-openapi.yml\n  - openapi/net2grid-customer-engagement-api-openapi.yml\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  sources:\n  - openapi/net2grid-customer-engagement-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/net2grid/authentication/net2grid-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Energy analytics
- Software-as-a-Service
- Grid Planning
- Customer Engagement
---
