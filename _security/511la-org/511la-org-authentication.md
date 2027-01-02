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
name: 511LA Authentication
name_suffix: Authentication
oauth_flows: []
overview: 511LA secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: 511LA
provider_slug: 511la-org
scheme_count: 1
schemes:
- description: Requires a developer key. For most calls, query string 'key' parameter is required.
  evidence:
  - note: URI parameter 'key' -- Developer Key, string, Required (same on every endpoint help page).
    url: https://511la.org/help/endpoint/cameras
  - http_status: 400
    note: 'Probed without a key: body <Error><Message>Invalid Key</Message></Error>.'
    url: https://511la.org/api/v2/get/cameras
  in: query
  name: developerKey
  obtain: A registered account is needed before you can sign up for a Developer API key. For new users, sign up for an account; otherwise log in and then you can request for an API key here.
  parameter: key
  signup: https://511la.org/my511/register
  type: apiKey
slug: 511la-org-authentication
source_filename: 511la-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: 511LA authentication\ngenerated: '2026-12-30'\nmethod: searched\nsource: https://511la.org/developers/doc\ndocs: https://511la.org/developers/doc\nschemes:\n- name: developerKey\n  type: apiKey\n  in: query\n  parameter: key\n  description: \"Requires a developer key. For most calls, query string 'key' parameter is required.\"\n  obtain: \"A registered account is needed before you can sign up for a Developer API key. For new users, sign up for an account; otherwise log in and then you can request for an API key here.\"\n  signup: https://511la.org/my511/register\n  evidence:\n  - url: https://511la.org/help/endpoint/cameras\n    note: \"URI parameter 'key' -- Developer Key, string, Required (same on every endpoint help page).\"\n  - url: https://511la.org/api/v2/get/cameras\n    http_status: 400\n    note: \"Probed without a key: body <Error><Message>Invalid Key</Message></Error>.\"\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/511la-org/authentication/511la-org-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Transportation
- Traffic
- Government
- Traveler Information
- Louisiana
- Open Data
---
