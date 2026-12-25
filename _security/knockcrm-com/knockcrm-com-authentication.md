---
anonymous_access: false
api_key_in: []
api_specs:
- filename: knockcrm-com-appointment-api-openapi.yml
  format: yaml
  label: Knock Appointment API
  slug: knockcrm-com-appointment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knockcrm-com/openapi/knockcrm-com-appointment-api-openapi.yml
- filename: knockcrm-com-community-api-openapi.yml
  format: yaml
  label: Knock Community API
  slug: knockcrm-com-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knockcrm-com/openapi/knockcrm-com-community-api-openapi.yml
- filename: knockcrm-com-prospect-api-openapi.yml
  format: yaml
  label: Knock Prospect API
  slug: knockcrm-com-prospect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knockcrm-com/openapi/knockcrm-com-prospect-api-openapi.yml
- filename: knockcrm-com-users-api-openapi.yml
  format: yaml
  label: Knock Users API
  slug: knockcrm-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knockcrm-com/openapi/knockcrm-com-users-api-openapi.yml
- filename: knockcrm-com-visit-api-openapi.yml
  format: yaml
  label: Knock Visit API
  slug: knockcrm-com-visit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knockcrm-com/openapi/knockcrm-com-visit-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Knock Authentication
name_suffix: Authentication
oauth_flows: []
overview: Knock declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Knock
provider_slug: knockcrm-com
scheme_count: 3
schemes:
- declared_as: header parameter on every operation (not a securityScheme)
  description: Authorization token
  example_in_spec: foo-789
  in: header
  name: apikey
  parameter: apikey
  type: apiKey
- description: Company Id (required on every operation)
  in: header
  name: company-id
  parameter: company-id
  type: context-header
- description: Property Id (required on every operation)
  in: header
  name: property-id
  parameter: property-id
  type: context-header
slug: knockcrm-com-authentication
source_filename: knockcrm-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: searched\nsource: https://developer.realpage.com/api/v2/public/apis/9afb6fc7-bce3-4d4d-81dd-08db41e9ea1b/doc\ndocs: https://developer.realpage.com/explore/api\nsummary: The Knock Syndication API declares no components.securitySchemes; every operation instead takes three required request headers. apikey (\"Authorization token\") carries the credential, and company-id (\"Company Id\") and property-id (\"Property Id\") scope the call to a company and property. Keys are issued through the RealPage AppPartner / vendor program (https://developer.realpage.com/get-started/vendor). No OAuth flow or scopes are documented.\nschemes:\n- name: apikey\n  type: apiKey\n  in: header\n  parameter: apikey\n  description: Authorization token\n  declared_as: header parameter on every operation (not a securityScheme)\n  example_in_spec: foo-789\n- name: company-id\n  type: context-header\n  in: header\n  parameter: company-id\n  description: Company Id (required\
  \ on every operation)\n- name: property-id\n  type: context-header\n  in: header\n  parameter: property-id\n  description: Property Id (required on every operation)\nonboarding: https://developer.realpage.com/get-started/vendor\n"
source_yaml_url: https://artifacts.apis.io/knockcrm-com/authentication/knockcrm-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- CRM
- Property Management
- Multifamily
- Real Estate
- Leasing
- PropTech
- RealPage
---
