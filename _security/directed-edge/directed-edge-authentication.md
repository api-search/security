---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Directed Edge Authentication
name_suffix: Authentication
oauth_flows: []
overview: Directed Edge declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Directed Edge
provider_slug: directed-edge
scheme_count: 1
schemes:
- credential_location: URL userinfo / Authorization header (username:password@webservices.directededge.com)
  description: '"We use HTTP Basic authentication exclusively at the moment." Credentials are issued at account creation; "In general the user name is the same as the database name." Passwords can be reset by Directed Edge but not recovered.'
  scheme: basic
  type: http
slug: directed-edge-authentication
source_filename: directed-edge-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://developer.directededge.com/article/REST_API\ndocs: https://developer.directededge.com/article/REST_API\nschemes:\n- type: http\n  scheme: basic\n  description: '\"We use HTTP Basic authentication exclusively at the moment.\" Credentials are issued at account creation; \"In general the user name is the same as the database name.\" Passwords can be reset by Directed Edge but not recovered.'\n  credential_location: URL userinfo / Authorization header (username:password@webservices.directededge.com)\ntransport:\n  https: optional\n  note: '\"The Directed Edge API allows for both HTTP and secured HTTPS connections.\"'\noauth2: false\n"
source_yaml_url: https://artifacts.apis.io/directed-edge/authentication/directed-edge-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Recommendations
- E-Commerce
- Personalization
- Shopify
- Machine Learning
- REST
---
