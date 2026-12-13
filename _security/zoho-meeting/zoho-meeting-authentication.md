---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zoho-meeting-openapi-generated.yml
  format: yaml
  label: Zoho Meeting REST API
  slug: rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-meeting/openapi/_ae-authored/zoho-meeting-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Zoho Meeting Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zoho Meeting declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Zoho Meeting
provider_slug: zoho-meeting
scheme_count: 1
schemes:
- authorizationUrl: https://accounts.zoho.com/oauth/v2/auth
  flow: authorizationCode
  header: 'Authorization: Zoho-oauthtoken {access_token}'
  note: Clients are registered in the Zoho API console; accounts host follows the account's data center (multi-DC).
  refresh: true
  tokenUrl: https://accounts.zoho.com/oauth/v2/token
  type: oauth2
slug: zoho-meeting-authentication
source_filename: zoho-meeting-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://www.zoho.com/meeting/api-integration/authentication.md\ndocs: https://www.zoho.com/meeting/api-integration/authentication.html\nschemes:\n- type: oauth2\n  flow: authorizationCode\n  authorizationUrl: https://accounts.zoho.com/oauth/v2/auth\n  tokenUrl: https://accounts.zoho.com/oauth/v2/token\n  refresh: true\n  header: 'Authorization: Zoho-oauthtoken {access_token}'\n  note: Clients are registered in the Zoho API console; accounts host follows the account's data center (multi-DC).\nadditional_headers:\n- name: X-ZSOURCE\n  description: Organization/Company Name (required per getting-started docs)\n"
source_yaml_url: https://artifacts.apis.io/zoho-meeting/authentication/zoho-meeting-authentication.yml
summary_line: 1 scheme
tags:
- Online Meetings
- Video Conferencing
- Webinars
- Collaboration
- Zoho
---
