---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: EventsAir Authentication
name_suffix: Authentication
oauth_flows: []
overview: EventsAir declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: EventsAir
provider_slug: eventsair
scheme_count: 1
schemes:
- credentials: API key = Client ID + Client Secret (+ Tenant ID), created by an EventsAir administrator as a user of Account Type "API Key" in Application Setup > Users, with Office selection and access permissions.
  flow: clientCredentials
  identity_provider: Microsoft Entra ID (login.microsoftonline.com)
  name: oauth2ClientCredentials
  refresh: No refresh token; request a new token with client credentials when expired.
  scopes:
  - https://eventsairprod.onmicrosoft.com/85d8f626-4e3d-4357-89c6-327d4e6d3d93/.default
  token_lifetime: The access token is valid for 60 minutes.
  token_url: https://login.microsoftonline.com/dff76352-1ded-46e8-96a4-1a83718b2d3a/oauth2/v2.0/token
  type: oauth2
  usage: 'Authorization: Bearer {{YOUR_ACCESS_TOKEN}}'
slug: eventsair-authentication
source_filename: eventsair-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: searched\nsource: https://developer.eventsair.com/docs/guides/access-token\ndocs: https://developer.eventsair.com/docs/guides/access-token\nschemes:\n- name: oauth2ClientCredentials\n  type: oauth2\n  flow: clientCredentials\n  identity_provider: Microsoft Entra ID (login.microsoftonline.com)\n  token_url: https://login.microsoftonline.com/dff76352-1ded-46e8-96a4-1a83718b2d3a/oauth2/v2.0/token\n  scopes:\n  - https://eventsairprod.onmicrosoft.com/85d8f626-4e3d-4357-89c6-327d4e6d3d93/.default\n  token_lifetime: The access token is valid for 60 minutes.\n  refresh: No refresh token; request a new token with client credentials when expired.\n  usage: 'Authorization: Bearer {{YOUR_ACCESS_TOKEN}}'\n  credentials: API key = Client ID + Client Secret (+ Tenant ID), created by an EventsAir administrator as a user of Account\n    Type \"API Key\" in Application Setup > Users, with Office selection and access permissions.\nunauthenticated_operations:\n\
  - healthcheck (TestQuery) does not require authentication\npermissions: Access is governed by the access permissions chosen for the API key user; webhooks additionally require the \"Enable\n  webhooks\" permission.\nrelated_docs:\n- https://developer.eventsair.com/docs/guides/create-api-key\n- https://developer.eventsair.com/docs/guides/issue-queries\n"
source_yaml_url: https://artifacts.apis.io/eventsair/authentication/eventsair-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Event
- Event Management
- Event Registration
- Virtual Events
- Hybrid Events
- GraphQL
---
