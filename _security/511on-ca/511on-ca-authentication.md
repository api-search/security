---
anonymous_access: false
api_key_in: []
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Ontario 511 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ontario 511 secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Ontario 511
provider_slug: 511on-ca
scheme_count: 1
schemes:
- description: Developer Key. For most calls, query string 'key' parameter is required.
  in: query
  name: key
  onboarding: A registered My511 account is needed before you can sign up for a Developer API key; the key is requested and displayed on the API Documentation page after logging in.
  signup: https://511on.ca/my511/register
  type: apiKey
slug: 511on-ca-authentication
source_filename: 511on-ca-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Ontario 511 authentication\ngenerated: '2026-12-30'\nmethod: searched\nsource: https://511on.ca/developers/doc\ndocs: https://511on.ca/developers/doc\nschemes:\n- type: apiKey\n  in: query\n  name: key\n  description: Developer Key. For most calls, query string 'key' parameter is required.\n  onboarding: A registered My511 account is needed before you can sign up for a Developer API key; the key is requested and displayed on the API Documentation page after logging in.\n  signup: https://511on.ca/my511/register\nobserved:\n- url: https://511on.ca/api/v2/get/event\n  method: GET\n  status: 400\n  body: <Error><Message>Invalid Key</Message></Error>\n  note: request sent without a key\n"
source_yaml_url: https://artifacts.apis.io/511on-ca/authentication/511on-ca-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Government
- Transportation
- Traffic
- Traveller Information
- Open Data
- Ontario
- Canada
---
