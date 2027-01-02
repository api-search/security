---
anonymous_access: false
api_key_in: []
api_specs:
- filename: quantstruct-app-api-openapi.yml
  format: yaml
  label: Quantstruct App API
  slug: quantstruct-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantstruct/openapi/quantstruct-app-api-openapi.yml
- filename: quantstruct-plant-api-openapi.yml
  format: yaml
  label: Quantstruct Plant API
  slug: quantstruct-plant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantstruct/openapi/quantstruct-plant-api-openapi.yml
- filename: quantstruct-user-api-openapi.yml
  format: yaml
  label: Quantstruct User API
  slug: quantstruct-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantstruct/openapi/quantstruct-user-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Quantstruct Authentication
name_suffix: Authentication
oauth_flows: []
overview: Quantstruct declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Quantstruct
provider_slug: quantstruct
scheme_count: 3
schemes:
- description: The contract says authentication state is isolated in an encrypted HttpOnly browser cookie. The contract declares no securitySchemes; this is read from info.description.
  in: cookie
  name: session-cookie
  type: apiKey
- description: 'Development mode: a SmartThings personal access token is validated and held in server memory (POST /app/api/auth/token, removed with DELETE /app/api/auth/token). The /app page says "Fast local testing · expires in 24 hours" and asks for device read and execute/control permissions.'
  name: smartthings-personal-access-token
  type: upstream-credential
- description: 'Production mode: the server redirects to SmartThings (GET /app/api/auth/oauth/start), receives an authorization code at https://quantstruct.com/app/oauth/callback, and stores encrypted access and refresh tokens; "The browser never sees either token."'
  flow: authorizationCode
  name: smartthings-oauth2
  type: oauth2
slug: quantstruct-authentication
source_filename: quantstruct-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://quantstruct.com/app\n- https://quantstruct.com/app/api/openapi.json\ndocs: https://quantstruct.com/app\nname: Quantstruct Laundry Control API authentication\nschemes:\n- name: session-cookie\n  type: apiKey\n  in: cookie\n  description: The contract says authentication state is isolated in an encrypted HttpOnly browser cookie. The contract declares no securitySchemes; this is read from info.description.\n- name: smartthings-personal-access-token\n  type: upstream-credential\n  description: 'Development mode: a SmartThings personal access token is validated and held in server memory (POST /app/api/auth/token, removed with DELETE /app/api/auth/token). The /app page says \"Fast local testing · expires in 24 hours\" and asks for device read and execute/control permissions.'\n- name: smartthings-oauth2\n  type: oauth2\n  flow: authorizationCode\n  description: 'Production mode: the server redirects to SmartThings (GET\
  \ /app/api/auth/oauth/start), receives an authorization code at https://quantstruct.com/app/oauth/callback, and stores encrypted access and refresh tokens; \"The browser never sees either token.\"'\nnote: Every credential here is a SmartThings credential that the Laundry Control app holds on the caller's behalf; Quantstruct issues no API keys of its own.\n"
source_yaml_url: https://artifacts.apis.io/quantstruct/authentication/quantstruct-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Robotics
- Hospitality
- Housekeeping
- Laundry
- Automation
- IoT
---
