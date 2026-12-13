---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Bitdefender Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bitdefender declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Bitdefender
provider_slug: bitdefender
scheme_count: 2
schemes:
- description: API calls are authenticated at HTTP protocol level using HTTP Basic Authentication; the client sends an Authorization header of 'Basic ' plus a Base64 string built from the API key generated in Control Center (My Account > Control Center API).
  name: basicApiKey
  scheme: basic
  type: http
- description: 'Service API keys are sent in the X-API-Key header (documented example: POST /v1.0/jsonrpc/network with X-API-Key: <your-service-api-key>).'
  header: X-API-Key
  in: header
  name: serviceApiKey
  type: apiKey
slug: bitdefender-authentication
source_filename: bitdefender-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Bitdefender authentication\ngenerated: '2026-11-24'\nmethod: searched\nsource: https://www.bitdefender.com/business/support/en/77209-125277-public-api.html\ndocs: https://www.bitdefender.com/business/support/en/77209-125277-public-api.html\nschemes:\n- name: basicApiKey\n  type: http\n  scheme: basic\n  description: \"API calls are authenticated at HTTP protocol level using HTTP Basic Authentication; the client sends an Authorization header of 'Basic ' plus a Base64 string built from the API key generated in Control Center (My Account > Control Center API).\"\n- name: serviceApiKey\n  type: apiKey\n  in: header\n  header: X-API-Key\n  description: \"Service API keys are sent in the X-API-Key header (documented example: POST /v1.0/jsonrpc/network with X-API-Key: <your-service-api-key>).\"\nnote: API keys are scoped to the APIs enabled for them; a call outside that scope returns JSON-RPC error -32001 Authorization error.\n"
source_yaml_url: https://artifacts.apis.io/bitdefender/authentication/bitdefender-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cybersecurity
- Endpoint Security
- XDR
- JSON-RPC
- Antivirus
---
