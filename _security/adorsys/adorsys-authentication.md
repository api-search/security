---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: adorsys-admin-api-controller-api-openapi.yml
  format: yaml
  label: adorsys Admin API Controller API
  slug: adorsys-admin-api-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-admin-api-controller-api-openapi.yml
- filename: adorsys-auth-state-consent-authorization-api-openapi.yml
  format: yaml
  label: adorsys Auth State Consent Authorization API
  slug: adorsys-auth-state-consent-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-auth-state-consent-authorization-api-openapi.yml
- filename: adorsys-from-aspsp-consent-authorization-api-openapi.yml
  format: yaml
  label: adorsys From ASPSP Consent Authorization API
  slug: adorsys-from-aspsp-consent-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-from-aspsp-consent-authorization-api-openapi.yml
- filename: adorsys-psu-authentication-and-consent-approval-api-openapi.yml
  format: yaml
  label: adorsys Psu Authentication and consent approval API
  slug: adorsys-psu-authentication-and-consent-approval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-psu-authentication-and-consent-approval-api-openapi.yml
- filename: adorsys-psu-authentication-api-openapi.yml
  format: yaml
  label: adorsys Psu Authentication API
  slug: adorsys-psu-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-psu-authentication-api-openapi.yml
- filename: adorsys-tpp-banking-api-account-information-service-ais-api-openapi.yml
  format: yaml
  label: adorsys TPP Banking API Account information service (AIS) API
  slug: adorsys-tpp-banking-api-account-information-service-ais-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-tpp-banking-api-account-information-service-ais-api-openapi.yml
- filename: adorsys-tpp-banking-api-payment-status-pis-api-openapi.yml
  format: yaml
  label: adorsys TPP Banking API Payment Status (PIS) API
  slug: adorsys-tpp-banking-api-payment-status-pis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-tpp-banking-api-payment-status-pis-api-openapi.yml
- filename: adorsys-tpp-banking-api-single-payment-pis-api-openapi.yml
  format: yaml
  label: adorsys TPP Banking API Single Payment (PIS) API
  slug: adorsys-tpp-banking-api-single-payment-pis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-tpp-banking-api-single-payment-pis-api-openapi.yml
- filename: adorsys-tppbanksearch-api-openapi.yml
  format: yaml
  label: adorsys Tpp Bank Search API
  slug: adorsys-tppbanksearch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-tppbanksearch-api-openapi.yml
- filename: adorsys-update-consent-authorization-api-openapi.yml
  format: yaml
  label: adorsys Update Consent Authorization API
  slug: adorsys-update-consent-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-update-consent-authorization-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: adorsys Authentication
name_suffix: Authentication
oauth_flows: []
overview: adorsys secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: adorsys
provider_slug: adorsys
scheme_count: 3
schemes:
- name: basicAuth
  scheme: basic
  sources:
  - openapi/adorsys-admin-openapi.yml
  type: http
- in: cookie
  name: sessionCookie
  parameter: sessionCookie
  sources:
  - openapi/adorsys-consent-openapi.yml
  type: apiKey
- in: cookie
  name: redirectCookie
  parameter: redirectCookie
  sources:
  - openapi/adorsys-consent-openapi.yml
  type: apiKey
slug: adorsys-authentication
source_filename: adorsys-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/adorsys-admin-openapi.yml, openapi/adorsys-consent-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  sources:\n  - openapi/adorsys-admin-openapi.yml\n- name: sessionCookie\n  type: apiKey\n  in: cookie\n  parameter: sessionCookie\n  sources:\n  - openapi/adorsys-consent-openapi.yml\n- name: redirectCookie\n  type: apiKey\n  in: cookie\n  parameter: redirectCookie\n  sources:\n  - openapi/adorsys-consent-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/adorsys/authentication/adorsys-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Open Banking
- PSD2
- Open Source
- Identity
- Software Engineering
- Fintech
---
