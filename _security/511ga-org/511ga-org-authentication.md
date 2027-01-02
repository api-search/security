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
name: 511GA Authentication
name_suffix: Authentication
oauth_flows: []
overview: 511GA secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: 511GA
provider_slug: 511ga-org
scheme_count: 1
schemes:
- description: Developer Key (string, Required) per the endpoint reference; 'For most calls, query string 'key' parameter is required.'
  in: query
  name: key
  observed:
    body: <Error><Message>Invalid Key</Message></Error>
    http_status: 400
    note: GET without a key, 2026-12-30
    url: https://511ga.org/api/v2/get/cameras?format=json
  obtain: Sign up for an account at https://511ga.org/my511/register, log in, then request an API key on https://511ga.org/developers/doc
  parameter: key
  type: apiKey
slug: 511ga-org-authentication
source_filename: 511ga-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://511ga.org/developers/doc\ndocs: https://511ga.org/developers/doc\nsummary: Every 511GA API call requires a developer key passed in the 'key' query-string parameter. A registered My511 account is needed before a developer key can be requested from the API Documentation page.\nschemes:\n- name: key\n  type: apiKey\n  in: query\n  parameter: key\n  description: Developer Key (string, Required) per the endpoint reference; 'For most calls, query string 'key' parameter is required.'\n  obtain: Sign up for an account at https://511ga.org/my511/register, log in, then request an API key on https://511ga.org/developers/doc\n  observed:\n    url: https://511ga.org/api/v2/get/cameras?format=json\n    http_status: 400\n    body: <Error><Message>Invalid Key</Message></Error>\n    note: GET without a key, 2026-12-30\n"
source_yaml_url: https://artifacts.apis.io/511ga-org/authentication/511ga-org-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Transportation
- Traffic
- Travel Information
- Government
- Georgia
- Cameras
- Road Conditions
- Electric Vehicle Charging
---
