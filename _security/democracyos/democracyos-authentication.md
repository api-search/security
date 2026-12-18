---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: DemocracyOS Authentication
name_suffix: Authentication
oauth_flows: []
overview: DemocracyOS declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: DemocracyOS
provider_slug: democracyos
scheme_count: 3
schemes:
- description: '"Secret signing key used for calculating and verifying the session signature. This value is required for encrypt and decrypt user sessions stored on cookies." (jwtSecret / JWT_SECRET)'
  in: cookie
  name: session-jwt-cookie
  type: apiKey
- description: Optional instance-wide Basic HTTP authentication (auth.basic.username / auth.basic.password).
  name: basic
  scheme: basic
  type: http
- description: Optional end-user sign-in with Facebook (auth.facebook.clientID / clientSecret / permissions). The docs say "`email` is the only one needed for DemocracyOS". This is a consumer of Facebook OAuth, not an OAuth server run by DemocracyOS.
  name: facebook-login
  type: oauth2
slug: democracyos-authentication
source_filename: democracyos-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://github.com/DemocracyOS/democracyos/blob/master/docs/configuration.md\ndocs: https://github.com/DemocracyOS/democracyos/blob/master/docs/configuration.md\nnote: Self-hosted application. Each instance operator configures these settings. There is no central API key issuance.\nschemes:\n- name: session-jwt-cookie\n  type: apiKey\n  in: cookie\n  description: '\"Secret signing key used for calculating and verifying the session signature. This value is required for encrypt and decrypt user sessions stored on cookies.\" (jwtSecret / JWT_SECRET)'\n- name: basic\n  type: http\n  scheme: basic\n  description: Optional instance-wide Basic HTTP authentication (auth.basic.username / auth.basic.password).\n- name: facebook-login\n  type: oauth2\n  description: Optional end-user sign-in with Facebook (auth.facebook.clientID / clientSecret / permissions). The docs say \"`email` is the only one needed for DemocracyOS\". This is a consumer\
  \ of Facebook OAuth, not an OAuth server run by DemocracyOS.\n"
source_yaml_url: https://artifacts.apis.io/democracyos/authentication/democracyos-authentication.yml
summary_line: 3 schemes
tags:
- Company
---
