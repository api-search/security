---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Jamespot Authentication
name_suffix: Authentication
oauth_flows: []
overview: Jamespot declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Jamespot
provider_slug: jamespot
scheme_count: 2
schemes:
- description: Application ID declared in the platform and the value of its associated key, passed as request headers.
  headers:
  - X-Com-Jamespot-Module-Name
  - X-Com-Jamespot-Module-Key
  in: header
  name: module-headers
  type: apiKey
- description: module (m) = Application ID, e.g. EXT-applicationName; date (d) = expiry of the call (YYYY-MM-DDThh:mm:ssTZD); key (k) = md5(applicationID '-' date '-' moduleKey).
  in: query
  name: module-signed-key
  parameters:
  - m
  - d
  - k
  type: apiKey
slug: jamespot-authentication
source_filename: jamespot-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Jamespot authentication\ngenerated: '2026-11-24'\nmethod: searched\nsource: https://9a1120e4-1f36-4bae-a4e3-bcac554a89fc.usrfiles.com/ugd/9a1120_613493eed5474d65b9db2ad2682e1a1f.pdf\ndocs: https://9a1120e4-1f36-4bae-a4e3-bcac554a89fc.usrfiles.com/ugd/9a1120_613493eed5474d65b9db2ad2682e1a1f.pdf\nschemes:\n- name: module-headers\n  type: apiKey\n  in: header\n  headers: [X-Com-Jamespot-Module-Name, X-Com-Jamespot-Module-Key]\n  description: Application ID declared in the platform and the value of its associated key, passed as request headers.\n- name: module-signed-key\n  type: apiKey\n  in: query\n  parameters: [m, d, k]\n  description: \"module (m) = Application ID, e.g. EXT-applicationName; date (d) = expiry of the call (YYYY-MM-DDThh:mm:ssTZD); key (k) = md5(applicationID '-' date '-' moduleKey).\"\nnote: Credentials are an application module declared inside a customer's Jamespot.Pro platform; there is no public self-serve key issuance.\n"
source_yaml_url: https://artifacts.apis.io/jamespot/authentication/jamespot-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Collaboration
- Enterprise Social Network
- Intranet
- Digital Workplace
- Sovereign Cloud
- France
---
