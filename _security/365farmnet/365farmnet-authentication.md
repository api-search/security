---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for the 365FarmNet REST API uses a JSON Web Token (Partner Token) sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: 365FarmNet Authentication
name_suffix: Authentication
oauth_flows: []
overview: 365FarmNet declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: 365FarmNet
provider_slug: 365farmnet
scheme_count: 1
schemes:
- evidence: All REST calls to the 365FarmNet backend need to authenticate with a JSON Web Token (JWT) in the HTTP authentication header ( Partner Token ).
  header: Authorization
  how_to_obtain: Partner receives an individual partner ID and secret; the Partner Token JWT is created and signed with the partner's secret and must contain the Connect Token.
  location: header
  name: Partner Token
  type: http-bearer
slug: 365farmnet-authentication
source_filename: 365farmnet-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.365farmnet.com/site/overview/authentication/
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.365farmnet.com/site/overview/authentication/\nsources:\n- https://developer.365farmnet.com/site/overview/authentication/\n- https://developer.365farmnet.com/site/onboarding/onboarding/\n- https://developer.365farmnet.com/site/onboarding/booking/\ndescription: Authentication for the 365FarmNet REST API uses a JSON Web Token (Partner Token) sent as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Partner Token\n  evidence: All REST calls to the 365FarmNet backend need to authenticate with a JSON Web Token (JWT) in the HTTP authentication header ( Partner\n    Token ).\n  location: header\n  header: Authorization\n  how_to_obtain: Partner receives an individual partner ID and secret; the Partner Token JWT is created and signed with the partner's secret and\n    must contain the Connect Token.\nnote: The Connect Token is passed as\
  \ a query parameter named jwt when the application is opened in an iframe, but the API itself requires the\n  Partner Token in the Authorization header.\ndocs: https://developer.365farmnet.com/site/overview/authentication/\n"
source_yaml_url: https://artifacts.apis.io/365farmnet/authentication/365farmnet-authentication.yml
summary_line: 1 scheme
tags:
- Agriculture
- Farm Management
- Software
- Data Analytics
- Compliance
---
