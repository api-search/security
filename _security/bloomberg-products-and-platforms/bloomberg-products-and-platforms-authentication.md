---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: probed
name: Bloomberg Products and Platforms Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bloomberg Products and Platforms declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Bloomberg Products and Platforms
provider_slug: bloomberg-products-and-platforms
scheme_count: 3
schemes:
- docs: https://developer.bloomberg.com/
  evidence: GET https://api.bloomberg.com/eap returned 401 {"error":"unauthorized_client","error_description":"No definition of jwt found in header or query string."}
  name: Bloomberg JWT (Data License / Enterprise Access Point REST)
  scheme: jwt
  type: http
- authorization_servers:
  - https://bsso.blpprofessional.com
  evidence: https://api.bloomberg.com/.well-known/oauth-protected-resource (200) names resource https://api.bloomberg.com and authorization server https://bsso.blpprofessional.com
  name: Bloomberg SSO authorization server
  type: oauth2
- docs: https://data.bloomberglp.com/professional/sites/10/2017/03/BLPAPI-Core-Developer-Guide.pdf
  name: BLPAPI session / B-PIPE application authorization
  note: BLPAPI connects to a local Terminal (localhost:8194) or a B-PIPE server and authorizes users or applications via the SDK's identity/authorization services; described in the BLPAPI Core Developer Guide PDF.
  type: proprietary
slug: bloomberg-products-and-platforms-authentication
source_filename: bloomberg-products-and-platforms-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Bloomberg Products and Platforms authentication\ngenerated: '2026-11-25'\nmethod: probed\nsource: https://api.bloomberg.com/.well-known/oauth-protected-resource\nschemes:\n- name: Bloomberg JWT (Data License / Enterprise Access Point REST)\n  type: http\n  scheme: jwt\n  evidence: GET https://api.bloomberg.com/eap returned 401 {\"error\":\"unauthorized_client\",\"error_description\":\"No definition of jwt found in header or query string.\"}\n  docs: https://developer.bloomberg.com/\n- name: Bloomberg SSO authorization server\n  type: oauth2\n  authorization_servers:\n  - https://bsso.blpprofessional.com\n  evidence: https://api.bloomberg.com/.well-known/oauth-protected-resource (200) names resource https://api.bloomberg.com and authorization server https://bsso.blpprofessional.com\n- name: BLPAPI session / B-PIPE application authorization\n  type: proprietary\n  note: BLPAPI connects to a local Terminal (localhost:8194) or a B-PIPE server and authorizes users or applications\
  \ via the SDK's identity/authorization services; described in the BLPAPI Core Developer Guide PDF.\n  docs: https://data.bloomberglp.com/professional/sites/10/2017/03/BLPAPI-Core-Developer-Guide.pdf\nnote: The developer portal requires sign-in for all reference documentation, so scheme details beyond these probed responses are not public.\n"
source_yaml_url: https://artifacts.apis.io/bloomberg-products-and-platforms/authentication/bloomberg-products-and-platforms-authentication.yml
summary_line: 3 schemes
tags:
- Product
- Platform
- Terminal
- Enterprise
- Financial Data
- Analytics
- Bloomberg
---
