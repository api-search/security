---
anonymous_access: false
api_key_in: []
api_specs:
- filename: withings-answers-api-openapi.yml
  format: yaml
  label: Withings Answers API
  slug: withings-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-answers-api-openapi.yml
- filename: withings-device-api-openapi.yml
  format: yaml
  label: Withings Device API
  slug: withings-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-device-api-openapi.yml
- filename: withings-dropshipment-api-openapi.yml
  format: yaml
  label: Withings Dropshipment API
  slug: withings-dropshipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-dropshipment-api-openapi.yml
- filename: withings-heart-api-openapi.yml
  format: yaml
  label: Withings Heart API
  slug: withings-heart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-heart-api-openapi.yml
- filename: withings-measure-api-openapi.yml
  format: yaml
  label: Withings Measure API
  slug: withings-measure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-measure-api-openapi.yml
- filename: withings-notify-api-openapi.yml
  format: yaml
  label: Withings Notify API
  slug: withings-notify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-notify-api-openapi.yml
- filename: withings-nudge-api-openapi.yml
  format: yaml
  label: Withings Nudge API
  slug: withings-nudge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-nudge-api-openapi.yml
- filename: withings-nudgecampaign-api-openapi.yml
  format: yaml
  label: Withings Nudgecampaign API
  slug: withings-nudgecampaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-nudgecampaign-api-openapi.yml
- filename: withings-order-api-openapi.yml
  format: yaml
  label: Withings Order API
  slug: withings-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-order-api-openapi.yml
- filename: withings-signature-api-openapi.yml
  format: yaml
  label: Withings Signature API
  slug: withings-signature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-signature-api-openapi.yml
- filename: withings-sleep-api-openapi.yml
  format: yaml
  label: Withings Sleep API
  slug: withings-sleep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-sleep-api-openapi.yml
- filename: withings-stetho-api-openapi.yml
  format: yaml
  label: Withings Stetho API
  slug: withings-stetho-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-stetho-api-openapi.yml
- filename: withings-survey-api-openapi.yml
  format: yaml
  label: Withings Survey API
  slug: withings-survey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-survey-api-openapi.yml
- filename: withings-user-api-openapi.yml
  format: yaml
  label: Withings User API
  slug: withings-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-user-api-openapi.yml
- filename: withings-oauth2-api-openapi.yml
  format: yaml
  label: Withings Oauth2 API
  slug: withings-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-oauth2-api-openapi.yml
- filename: withings-raw-data-api-openapi.yml
  format: yaml
  label: Withings Raw Data API
  slug: withings-raw-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-raw-data-api-openapi.yml
auth_types: []
description: Withings uses OAuth 2.0 for authentication.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Withings Authentication
name_suffix: Authentication
oauth_flows: []
overview: Withings declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Withings
provider_slug: withings
scheme_count: 2
schemes:
- authorize_url: https://account.withings.com/oauth2_user/authorize2
  evidence: The goal of the OAuth 2.0 web flow is to allow your application to access a user’s health data from their Withings account securely.
  flows:
  - authorization_code
  how_to_obtain: Register an application in the Withings developer portal to receive a client_id and client_secret.
  name: Withings OAuth2
  scopes:
  - user.activity
  - user.metrics
  - user.info
  - user.sleepevents
  type: oauth2
- evidence: It must be passed as a Bearer token in the Authorization header.
  header: Authorization
  how_to_obtain: Obtain the access_token via the OAuth2 token endpoint after exchanging the authorization code.
  location: header
  name: Bearer token
  token_url: https://wbsapi.withings.net/v2/oauth2
  type: http-bearer
slug: withings-authentication
source_filename: withings-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.withings.com/developer-guide/v3/integration-guide/public-health-data-api/get-access/oauth-authorization-url/
source_yaml: "generated: '2026-12-13'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.withings.com/developer-guide/v3/integration-guide/public-health-data-api/get-access/oauth-authorization-url/\nsources:\n- https://developer.withings.com/developer-guide/v3/integration-guide/public-health-data-api/get-access/oauth-authorization-url/\n- https://developer.withings.com/developer-guide/v3/integration-guide/public-health-data-api/get-access/oauth-web-flow/\n- https://developer.withings.com/developer-guide/v3/integration-guide/bulkship-cellular/get-access/access-and-refresh-tokens/\n- https://developer.withings.com/developer-guide/v3/integration-guide/bulkship-sdk/get-access/access-and-refresh-tokens/\ndescription: Withings uses OAuth 2.0 for authentication.\nschemes:\n- type: oauth2\n  name: Withings OAuth2\n  evidence: The goal of the OAuth 2.0 web flow is to allow your application to access a user’s health data from their Withings account securely.\n\
  \  flows:\n  - authorization_code\n  authorize_url: https://account.withings.com/oauth2_user/authorize2\n  scopes:\n  - user.activity\n  - user.metrics\n  - user.info\n  - user.sleepevents\n  how_to_obtain: Register an application in the Withings developer portal to receive a client_id and client_secret.\n- type: http-bearer\n  name: Bearer token\n  evidence: It must be passed as a Bearer token in the Authorization header.\n  location: header\n  header: Authorization\n  token_url: https://wbsapi.withings.net/v2/oauth2\n  how_to_obtain: Obtain the access_token via the OAuth2 token endpoint after exchanging the authorization code.\ndocs: https://developer.withings.com/developer-guide/v3/integration-guide/public-health-data-api/get-access/oauth-authorization-url/\n"
source_yaml_url: https://artifacts.apis.io/withings/authentication/withings-authentication.yml
summary_line: 2 schemes
tags:
- Health
- Wearables
- Connected Devices
- Body Composition
- Sleep Tracking
- Blood Pressure
- Activity Tracking
- Remote Patient Monitoring
- OAuth
- Webhook
- Wellness
- Authentication
---
