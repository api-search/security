---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: abb-com-auth-api-openapi.yml
  format: yaml
  label: ABB Auth API
  slug: abb-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-auth-api-openapi.yml
- filename: abb-com-companies-api-openapi.yml
  format: yaml
  label: ABB Companies API
  slug: abb-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-companies-api-openapi.yml
- filename: abb-com-devices-api-openapi.yml
  format: yaml
  label: ABB Devices API
  slug: abb-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-devices-api-openapi.yml
- filename: abb-com-drives-api-openapi.yml
  format: yaml
  label: ABB Drives API
  slug: abb-com-drives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-drives-api-openapi.yml
- filename: abb-com-experimental-api-api-openapi.yml
  format: yaml
  label: ABB experimental API
  slug: abb-com-experimental-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-experimental-api-api-openapi.yml
- filename: abb-com-locations-api-openapi.yml
  format: yaml
  label: ABB Locations API
  slug: abb-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-locations-api-openapi.yml
- filename: abb-com-maintenanceplans-api-openapi.yml
  format: yaml
  label: ABB Maintenance Plans API
  slug: abb-com-maintenanceplans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-maintenanceplans-api-openapi.yml
- filename: abb-com-rest-api-openapi.yml
  format: yaml
  label: ABB Rest API
  slug: abb-com-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-rest-api-openapi.yml
- filename: abb-com-serviceevents-api-openapi.yml
  format: yaml
  label: ABB Service Events API
  slug: abb-com-serviceevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-serviceevents-api-openapi.yml
- filename: abb-com-sites-api-openapi.yml
  format: yaml
  label: ABB Sites API
  slug: abb-com-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-sites-api-openapi.yml
- filename: abb-com-user-api-openapi.yml
  format: yaml
  label: ABB User API
  slug: abb-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-user-api-openapi.yml
- filename: abb-com-users-api-openapi.yml
  format: yaml
  label: ABB Users API
  slug: abb-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-users-api-openapi.yml
- filename: abb-com-users-data-api-openapi.yml
  format: yaml
  label: ABB Users / Data API
  slug: abb-com-users-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-users-data-api-openapi.yml
- filename: abb-com-values-api-openapi.yml
  format: yaml
  label: ABB Values API
  slug: abb-com-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-values-api-openapi.yml
- filename: abb-com-ws-api-openapi.yml
  format: yaml
  label: ABB Ws API
  slug: abb-com-ws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-com/openapi/abb-com-ws-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: ABB Authentication
name_suffix: Authentication
oauth_flows: []
overview: ABB secures its APIs with apiKey, http, and oauth2 across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ABB
provider_slug: abb-com
scheme_count: 5
schemes:
- name: basicAuth
  scheme: basic
  sources:
  - openapi/abb-com-free-at-home-local-api-openapi.yml
  type: http
- description: Type "Bearer" followed by a space and JWT token.
  in: header
  name: bearerAuth
  parameter: Authorization
  sources:
  - openapi/abb-com-mybuildings-energy-api-openapi.yml
  type: apiKey
- in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/abb-com-mybuildings-energy-api-openapi.yml
  type: apiKey
- applies_to:
  - ABB free@home Cloud API
  - ABB Welcome IP Cloud API
  description: The myBuildings portal acts as OAuth2 authorization server; it supports the Authorisation Code Grant and the Refresh Token Grant, with an ABB-run OAuth2 helper (POST /external/oauth2helper/config/{client_id}) for devices that cannot provide a predictable redirect URL. Production API domain api.eu.mybuildings.abb.com.
  flows:
  - authorizationCode
  - refreshToken
  name: myBuildingsOAuth2
  source: https://developer.eu.mybuildings.abb.com/oauth2_authentication_flow
  type: oauth2
- applies_to:
  - ABB free@home Cloud API
  - ABB LCA Web API
  description: Azure API Management subscription key sent alongside the OAuth2 bearer token on free@home cloud API calls; ABB Motion's APIM portal lists the same header (or subscription-key query parameter) for the LCA Web API.
  in: header
  name: apimSubscriptionKey
  parameter: Ocp-Apim-Subscription-Key
  source: https://developer.eu.mybuildings.abb.com/fah_cloud/concepts
  type: apiKey
slug: abb-com-authentication
source_filename: abb-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://developer.eu.mybuildings.abb.com/oauth2_authentication_flow\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  sources:\n  - openapi/abb-com-free-at-home-local-api-openapi.yml\n- name: bearerAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: Type \"Bearer\" followed by a space and JWT token.\n  sources:\n  - openapi/abb-com-mybuildings-energy-api-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/abb-com-mybuildings-energy-api-openapi.yml\n- name: myBuildingsOAuth2\n  type: oauth2\n  flows:\n  - authorizationCode\n  - refreshToken\n  description: The myBuildings portal acts as OAuth2 authorization server; it supports the Authorisation Code Grant and the Refresh Token Grant, with an ABB-run OAuth2 helper (POST /external/oauth2helper/config/{client_id})\
  \ for devices that cannot provide a predictable redirect URL. Production API domain api.eu.mybuildings.abb.com.\n  applies_to:\n  - ABB free@home Cloud API\n  - ABB Welcome IP Cloud API\n  source: https://developer.eu.mybuildings.abb.com/oauth2_authentication_flow\n- name: apimSubscriptionKey\n  type: apiKey\n  in: header\n  parameter: Ocp-Apim-Subscription-Key\n  description: Azure API Management subscription key sent alongside the OAuth2 bearer token on free@home cloud API calls; ABB Motion's APIM portal lists the same header (or subscription-key query parameter) for the LCA Web API.\n  applies_to:\n  - ABB free@home Cloud API\n  - ABB LCA Web API\n  source: https://developer.eu.mybuildings.abb.com/fah_cloud/concepts\nderived_from: openapi/abb-com-free-at-home-local-api-openapi.yml, openapi/abb-com-mybuildings-energy-api-openapi.yml\ndocs: https://developer.eu.mybuildings.abb.com/oauth2_authentication_flow\nonboarding: 'Developer access to the cloud APIs is approval-based: request the\
  \ developer role in the portal (or by email to the Smarter Home developer team), then request authorization for a product; credentials are issued after review.'\ndocs_more:\n- https://developer.eu.mybuildings.abb.com/fah_cloud/concepts\n- https://developer.eu.mybuildings.abb.com/abb-smart-ems-energy-cloud-api\n- https://developer.eu.mybuildings.abb.com/fah_local\n"
source_yaml_url: https://artifacts.apis.io/abb-com/authentication/abb-com-authentication.yml
summary_line: apiKey/http/oauth2 · 5 schemes
tags:
- Company
- Electrification
- Automation
- Smart Buildings
- Home Automation
- Energy Management
- Industrial
- IoT
- Drives
---
