---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PayMate Authentication
name_suffix: Authentication
oauth_flows: []
overview: PayMate declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PayMate
provider_slug: paymateindia
scheme_count: 2
schemes:
- description: Every API request has to be authenticated by using the keys provided after successful signup. The authentication keys are to be passed in the headers in the key value format for each request.
  headers:
  - MerchantIdentification
  - TerminalIdentification
  - XpressID
  - Email
  in: header
  name: PayMate header keys
  role_note: If the UserEmail is absent the API will assume the Admin user role
  type: apiKey
- description: The JSON data in request and response will be encrypted with AES 256 bit encryption logic using the keys and IV provided.
  name: AES-256 payload encryption
  note: AES key and IV are issued under Account Settings - API Settings; "The AES encryption key and IV can be changed anytime due to security reasons."
  type: payload-encryption
slug: paymateindia-authentication
source_filename: paymateindia-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://paymate.in/paymateapi/APIDoc.html\ndocs: https://paymate.in/paymateapi/APIDoc.html\nname: PayMate authentication\nschemes:\n- name: PayMate header keys\n  type: apiKey\n  in: header\n  headers:\n  - MerchantIdentification\n  - TerminalIdentification\n  - XpressID\n  - Email\n  description: \"Every API request has to be authenticated by using the keys provided after successful signup. The authentication keys are to be passed in the headers in the key value format for each request.\"\n  role_note: \"If the UserEmail is absent the API will assume the Admin user role\"\n- name: AES-256 payload encryption\n  type: payload-encryption\n  description: \"The JSON data in request and response will be encrypted with AES 256 bit encryption logic using the keys and IV provided.\"\n  note: AES key and IV are issued under Account Settings - API Settings; \"The AES encryption key and IV can be changed anytime due to security reasons.\"\
  \nprerequisites:\n- Signup on PayMate\n- Complete KYC Verification\n- Upgrade to a subscription plan which provides API access\n- Whitelist the domain name or IP address from where the API will be accessed\noauth: false\nnote: No OAuth, OIDC or token endpoint is documented. Error 192 \"No Method Access for ip\" reflects the IP whitelisting requirement.\n"
source_yaml_url: https://artifacts.apis.io/paymateindia/authentication/paymateindia-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Payments
- B2B Payments
- Fintech
- Supply Chain Finance
- Accounts Payable
- Accounts Receivable
- India
---
