---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: whip-around-assets-api-openapi.yml
  format: yaml
  label: Whip Around Assets API
  slug: whip-around-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-assets-api-openapi.yml
- filename: whip-around-authorization-api-openapi.yml
  format: yaml
  label: Whip Around Authorization API
  slug: whip-around-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-authorization-api-openapi.yml
- filename: whip-around-businesses-api-openapi.yml
  format: yaml
  label: Whip Around Businesses API
  slug: whip-around-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-businesses-api-openapi.yml
- filename: whip-around-custom-fields-api-openapi.yml
  format: yaml
  label: Whip Around Custom Fields API
  slug: whip-around-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-custom-fields-api-openapi.yml
- filename: whip-around-defects-api-openapi.yml
  format: yaml
  label: Whip Around Defects API
  slug: whip-around-defects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-defects-api-openapi.yml
- filename: whip-around-drivers-api-openapi.yml
  format: yaml
  label: Whip Around Drivers API
  slug: whip-around-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-drivers-api-openapi.yml
- filename: whip-around-forms-api-openapi.yml
  format: yaml
  label: Whip Around Forms API
  slug: whip-around-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-forms-api-openapi.yml
- filename: whip-around-fuel-api-openapi.yml
  format: yaml
  label: Whip Around Fuel API
  slug: whip-around-fuel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-fuel-api-openapi.yml
- filename: whip-around-inspections-api-openapi.yml
  format: yaml
  label: Whip Around Inspections API
  slug: whip-around-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-inspections-api-openapi.yml
- filename: whip-around-integrations-api-openapi.yml
  format: yaml
  label: Whip Around Integrations API
  slug: whip-around-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-integrations-api-openapi.yml
- filename: whip-around-inventory-api-openapi.yml
  format: yaml
  label: Whip Around Inventory API
  slug: whip-around-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-inventory-api-openapi.yml
- filename: whip-around-qci-inspections-api-openapi.yml
  format: yaml
  label: Whip Around QCI inspections API
  slug: whip-around-qci-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-qci-inspections-api-openapi.yml
- filename: whip-around-reports-api-openapi.yml
  format: yaml
  label: Whip Around Reports API
  slug: whip-around-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-reports-api-openapi.yml
- filename: whip-around-reseller-api-openapi.yml
  format: yaml
  label: Whip Around Reseller API
  slug: whip-around-reseller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-reseller-api-openapi.yml
- filename: whip-around-services-api-openapi.yml
  format: yaml
  label: Whip Around Services API
  slug: whip-around-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-services-api-openapi.yml
- filename: whip-around-teams-api-openapi.yml
  format: yaml
  label: Whip Around Teams API
  slug: whip-around-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-teams-api-openapi.yml
- filename: whip-around-telematics-api-openapi.yml
  format: yaml
  label: Whip Around Telematics API
  slug: whip-around-telematics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-telematics-api-openapi.yml
- filename: whip-around-users-api-openapi.yml
  format: yaml
  label: Whip Around Users API
  slug: whip-around-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-users-api-openapi.yml
- filename: whip-around-vehicles-api-openapi.yml
  format: yaml
  label: Whip Around Vehicles API
  slug: whip-around-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-vehicles-api-openapi.yml
- filename: whip-around-vendors-api-openapi.yml
  format: yaml
  label: Whip Around Vendors API
  slug: whip-around-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-vendors-api-openapi.yml
- filename: whip-around-work-orders-api-openapi.yml
  format: yaml
  label: Whip Around Work Orders API
  slug: whip-around-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whip-around/openapi/whip-around-work-orders-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Whip Around Authentication
name_suffix: Authentication
oauth_flows: []
overview: Whip Around secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Whip Around
provider_slug: whip-around
scheme_count: 2
schemes:
- description: API keys should be provided in the x-api-key header every time you make a request (current Public API v4 portal and ReadMe hub).
  in: header
  key_creation: Profile page > API management tab > Create an API key; you must be an admin of your business. Keys can be revoked with Delete.
  key_types:
  - description: limited access; cannot reach integration-only APIs (e.g. creating fuel transactions).
    name: Personal
  - description: everything a personal key can do, plus APIs specific to the integration type (e.g. telematics keys can create defects and update an asset's odometer).
    name: Integration
  name: default
  parameter: x-api-key
  sources:
  - openapi/whip-around-public-api-openapi.yml
  type: apiKey
- description: 'The Client token (legacy v2 API documentation spec). The help-center article for the v4 API also says "Authorization: Bearer {API Key}", which conflicts with the x-api-key header in the current spec and ReadMe hub.'
  in: header
  name: APIKeyAuth
  parameter: Authorization
  sources:
  - openapi/whip-around-api-documentation-api-openapi.yml
  type: apiKey
slug: whip-around-authentication
source_filename: whip-around-authentication.yml
source_heading: Authentication Profile
source_url: https://whiparound-public-api.readme.io/reference/permissions
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://whiparound-public-api.readme.io/reference/permissions\ndocs: https://whiparound-public-api.readme.io/reference/permissions\nsources:\n- https://whiparound-public-api.readme.io/reference/permissions\n- https://help.whiparound.com/en/articles/7208193-how-to-use-the-whip-around-restful-api\n- https://cdn-static-assets-alt.whip-around.com/api-docs/public/openapi.yaml\nsummary:\n  types: [apiKey]\n  api_key_in: [header]\nschemes:\n- name: default\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: API keys should be provided in the x-api-key header every time you make a request (current Public API v4 portal and ReadMe hub).\n  key_creation: Profile page > API management tab > Create an API key; you must be an admin of your business. Keys can be revoked with Delete.\n  key_types:\n  - name: Personal\n    description: limited access; cannot reach integration-only APIs (e.g. creating fuel transactions).\n\
  \  - name: Integration\n    description: everything a personal key can do, plus APIs specific to the integration type (e.g. telematics keys can create defects and update an asset's odometer).\n  sources: [openapi/whip-around-public-api-openapi.yml]\n- name: APIKeyAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: >-\n    The Client token (legacy v2 API documentation spec). The help-center article for the v4 API also says \"Authorization: Bearer {API Key}\", which conflicts with the x-api-key header in the current spec and ReadMe hub.\n  sources: [openapi/whip-around-api-documentation-api-openapi.yml]\nnote: No OAuth is documented for the public API, so no scopes artifact is written. The reseller surface can create/delete integration API keys for managed customers (createIntegrationAPIKeyForAManagedCustomer / deleteIntegrationAPIKeyForAManagedCustomer).\n"
source_yaml_url: https://artifacts.apis.io/whip-around/authentication/whip-around-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Fleet Management
- Vehicle Inspections
- DVIR
- Fleet Maintenance
- Transportation
- Mobile App
---
