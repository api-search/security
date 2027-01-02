---
anonymous_access: false
api_key_in: []
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: 1eFile Authentication
name_suffix: Authentication
oauth_flows: []
overview: 1eFile secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: 1eFile
provider_slug: 1efile-com
scheme_count: 2
schemes:
- description: Client token issued by 1eFile on request ("Request client token ( your_client_token ) by emailing" 1eFile). Sent as the clienttoken header on the authenticate call.
  header: clienttoken
  in: header
  name: clienttoken
  obtain: Request by email to 1eFile; not self-serve.
  type: apiKey
- description: Auth token returned as item.auth_token by POST /v2/{state}/user/authenticate (username + password of an eFiling account, sent in a data envelope with the clienttoken header). Sent as the authtoken header on case search and eFile calls.
  header: authtoken
  in: header
  name: authtoken
  note: Documented only; the authentication endpoint was not called.
  token_endpoint: https://api-stage.1efile.com/v2/{state}/user/authenticate
  type: apiKey
slug: 1efile-com-authentication
source_filename: 1efile-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://1efile.com/court-efile-api-quickstart\ndocs: https://1efile.com/court-efile-api-quickstart\nsummary:\n  types:\n  - apiKey\n  flow: A client token (requested by email) plus eFiling account credentials are exchanged for an auth token, which is then sent on subsequent calls.\nschemes:\n- name: clienttoken\n  type: apiKey\n  in: header\n  header: clienttoken\n  description: 'Client token issued by 1eFile on request (\"Request client token ( your_client_token ) by emailing\" 1eFile). Sent as the clienttoken header on the authenticate call.'\n  obtain: Request by email to 1eFile; not self-serve.\n- name: authtoken\n  type: apiKey\n  in: header\n  header: authtoken\n  description: Auth token returned as item.auth_token by POST /v2/{state}/user/authenticate (username + password of an eFiling account, sent in a data envelope with the clienttoken header). Sent as the authtoken header on case search and eFile calls.\n  token_endpoint:\
  \ https://api-stage.1efile.com/v2/{state}/user/authenticate\n  note: Documented only; the authentication endpoint was not called.\n"
source_yaml_url: https://artifacts.apis.io/1efile-com/authentication/1efile-com-authentication.yml
summary_line: apiKey · header clienttoken, authtoken · 2 schemes
tags:
- Company
- Legal
- Court eFiling
- Legal Technology
- Process Service
- Bulk Filing
- Government
---
