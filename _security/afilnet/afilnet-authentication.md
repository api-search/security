---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Afilnet Authentication
name_suffix: Authentication
oauth_flows: []
overview: Afilnet declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Afilnet
provider_slug: afilnet
scheme_count: 1
schemes:
- description: Every HTTP API request carries user ("User and e-mail of your Afilnet account") and password ("Password of your Afilnet account") as compulsory query parameters.
  in: query
  name: user-password-query
  parameters:
  - user
  - password
  type: apiKey
slug: afilnet-authentication
source_filename: afilnet-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Afilnet authentication\ngenerated: '2026-12-02'\nmethod: searched\nsource: https://www.afilnet.com/en/sms-api/\ndocs: https://www.afilnet.com/en/sms-api/\nschemes:\n- name: user-password-query\n  type: apiKey\n  in: query\n  parameters:\n  - user\n  - password\n  description: Every HTTP API request carries user (\"User and e-mail of your Afilnet account\") and password (\"Password of your Afilnet account\") as compulsory query parameters.\nnotes:\n- The SMS API docs state Afilnet provides IP white-list filters for the SMS API.\n"
source_yaml_url: https://artifacts.apis.io/afilnet/authentication/afilnet-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Communications
- SMS
- Voice
- Email
- Two Factor
---
