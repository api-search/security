---
anonymous_access: false
api_key_in: []
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: ACAPS Authentication
name_suffix: Authentication
oauth_flows: []
overview: ACAPS secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ACAPS
provider_slug: acaps-org
scheme_count: 1
schemes:
- evidence: 'Live unauthenticated GET returned 401 with "WWW-Authenticate: Token" (observed 2026-12-30)'
  in: header
  name: Authorization
  note: Header format follows the WWW-Authenticate challenge (Token scheme). The token-issuing endpoint was not called (probe-safety rules); the community R wrapper https://github.com/RenRMT/acaps (third party) describes exchanging a registered username and password for a token.
  scheme: token
  type: http
slug: acaps-org-authentication
source_filename: acaps-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: https://api.acaps.org/api/v1/inform-severity-index/Dec2026/\nsummary: >-\n  The ACAPS API (a Django REST Framework service at api.acaps.org) requires a token on every\n  dataset endpoint. An unauthenticated GET returns HTTP 401 with the header\n  \"WWW-Authenticate: Token\" and the body {\"detail\":\"Authentication credentials were not provided.\"}.\n  Tokens are tied to a free ACAPS API account (the API site links \"Login/ Register\"); the\n  reference documentation itself is only shown after login.\ndocs: https://api.acaps.org/\nschemes:\n- type: http\n  scheme: token\n  name: Authorization\n  in: header\n  evidence: 'Live unauthenticated GET returned 401 with \"WWW-Authenticate: Token\" (observed 2026-12-30)'\n  note: >-\n    Header format follows the WWW-Authenticate challenge (Token scheme). The token-issuing\n    endpoint was not called (probe-safety rules); the community R wrapper\n    https://github.com/RenRMT/acaps (third\
  \ party) describes exchanging a registered\n    username and password for a token.\n"
source_yaml_url: https://artifacts.apis.io/acaps-org/authentication/acaps-org-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Humanitarian
- Crisis Data
- Open Data
- Datasets
- Risk Analysis
- Non-Profit
---
