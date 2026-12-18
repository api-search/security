---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: FarmDrop Authentication
name_suffix: Authentication
oauth_flows: []
overview: FarmDrop declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: FarmDrop
provider_slug: farmdrop
scheme_count: 1
schemes:
- description: The 2013 FarmDrop API v1 blueprint (Apiary, FarmDrop GitHub org) shows requests carrying an X-AUTH-TOKEN header whose value is the user authentication_token returned by "Login User [POST] /users/login". Some resources are described as ADMIN ONLY or ADMIN or KEEPER ONLY (role-based).
  header: X-AUTH-TOKEN
  in: header
  name: X-AUTH-TOKEN
  type: apiKey
slug: farmdrop-authentication
source_filename: farmdrop-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://github.com/FarmDrop/farmdrop-v4-api-docs/blob/master/apiary.apib\ndocs: https://github.com/FarmDrop/farmdrop-v4-api-docs/blob/master/apiary.apib\nhistorical: true\nschemes:\n- name: X-AUTH-TOKEN\n  type: apiKey\n  in: header\n  header: X-AUTH-TOKEN\n  description: 'The 2013 FarmDrop API v1 blueprint (Apiary, FarmDrop GitHub org) shows requests carrying an X-AUTH-TOKEN header whose value is the user authentication_token returned by \"Login User [POST] /users/login\". Some resources are described as ADMIN ONLY or ADMIN or KEEPER ONLY (role-based).'\nnote: Historical documentation only. The blueprint's HOST is http://api-staging.farmdrop.co.uk/api; FarmDrop collapsed in December 2021 and was not probed (no auth endpoints were called).\n"
source_yaml_url: https://artifacts.apis.io/farmdrop/authentication/farmdrop-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Grocery
- Food Delivery
- E-Commerce
- Local Food
- United Kingdom
- Defunct
---
