---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: dcs plus Authentication
name_suffix: Authentication
oauth_flows: []
overview: dcs plus declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: dcs plus
provider_slug: dcsplus-net
scheme_count: 1
schemes:
- credentials_issued: The API endpoint and Application ID are provided by dcs plus during the installation process.
  description: '"TRIP REST API''s can be accessed using an unique application ID. Based on the application ID, a request can be performed to obtain a token key." Every request carries applicationId and timestamp (current Unix timestamp) as query string parameters plus the token in the Authorization header; the docs also describe an x-hash header. The token value header and the x-hash header are configurable per installation.'
  expiry: Token time to live and number of requests per token are configurable; an expired token returns HTTP 511 "Token expired, please refresh token before make another request".
  header: Authorization
  in: header
  name: TRIP application token
  refresh_endpoint: POST /en/authentication/token/refresh
  token_endpoint: GET /en/authentication/token/generate
  type: apiKey
slug: dcsplus-net-authentication
source_filename: dcsplus-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://developers.dcsplus.net/trip/doc/api\ndocs: https://developers.dcsplus.net/trip/doc/api\nschemes:\n- name: TRIP application token\n  type: apiKey\n  in: header\n  header: Authorization\n  description: '\"TRIP REST API''s can be accessed using an unique application ID. Based on the application ID, a request can be performed to obtain a token key.\" Every request carries applicationId and\n    timestamp (current Unix timestamp) as query string parameters plus the token in the Authorization header; the docs also describe an x-hash header. The token value header and the x-hash header are configurable\n    per installation.'\n  token_endpoint: GET /en/authentication/token/generate\n  refresh_endpoint: POST /en/authentication/token/refresh\n  credentials_issued: The API endpoint and Application ID are provided by dcs plus during the installation process.\n  expiry: Token time to live and number of requests per token are configurable;\
  \ an expired token returns HTTP 511 \"Token expired, please refresh token before make another request\".\nnote: Read from the docs only; no authentication endpoint was called. End-user accounts (register, login, MFA, social login) are an application feature of the TRIP API, not the API client credential.\n"
source_yaml_url: https://artifacts.apis.io/dcsplus-net/authentication/dcsplus-net-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Travel
- Travel Technology
- Booking Engine
- ERP
- Online Travel Agency
- Website Builder
- Inventory and Distribution
---
