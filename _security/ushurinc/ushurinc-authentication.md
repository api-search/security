---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Ushur Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ushur declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Ushur
provider_slug: ushurinc
scheme_count: 3
schemes:
- description: 'POST https://instance.ushur.me/api/rest/accounts/login with {"email","password"} returns a tokenId, tokenLeaseTime and tokenRenewThreshold. The docs say: "tokenLeaseTime The lease duration is time to live value: the time in minutes for which the token is valid" and "tokenRenewThreshold The maximum number of times the token can be renewed."'
  name: login-token
  refresh: 'POST with "Authorization: Bearer <TOKEN>" and no request body; it returns a new tokenId.'
  refresh_url: https://instance.ushur.me/api/rest/accounts/tokens/refresh
  scheme: bearer
  token_url: https://instance.ushur.me/api/rest/accounts/login
  type: http
- description: 'The legacy command-style endpoints (/infoQuery/*, /infoSet/*, /initUshur, /uneda/data/*) take the token as a JSON body field. The docs say: "For any API operation other than the signup, the caller is expected to pass the credential which is this token Id that is returned upon a successful login submission. This tokenId must be sent in all API requests for other services."'
  in: body
  name: tokenId-in-body
  parameter: tokenId
  type: apiKey
- description: End-user phone verification under Authentication Services (/rest/account/phoneAuthService, then /rest/account/phoneAuthConfirm).
  name: end-user-phone-otp
  type: otp
slug: ushurinc-authentication
source_filename: ushurinc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.ushur.me/ushurapidoc/\ndocs: https://api.ushur.me/ushurapidoc/\nnote: No OpenAPI is published. This profile was read from the public Slate reference (Account OPS > Sign In / RenewToken). Per probe-safety rules the auth endpoints were read from the docs only and never called.\nschemes:\n- name: login-token\n  type: http\n  scheme: bearer\n  description: 'POST https://instance.ushur.me/api/rest/accounts/login with {\"email\",\"password\"} returns a tokenId, tokenLeaseTime and tokenRenewThreshold. The docs say: \"tokenLeaseTime The lease duration is time to live value: the time in minutes for which the token is valid\" and \"tokenRenewThreshold The maximum number of times the token can be renewed.\"'\n  token_url: https://instance.ushur.me/api/rest/accounts/login\n  refresh_url: https://instance.ushur.me/api/rest/accounts/tokens/refresh\n  refresh: 'POST with \"Authorization: Bearer <TOKEN>\" and no request body; it\
  \ returns a new tokenId.'\n- name: tokenId-in-body\n  type: apiKey\n  in: body\n  parameter: tokenId\n  description: 'The legacy command-style endpoints (/infoQuery/*, /infoSet/*, /initUshur, /uneda/data/*) take the token as a JSON body field. The docs say: \"For any API operation other than the signup, the caller is expected to pass the credential which is this token Id that is returned upon a successful login submission. This tokenId must be sent in all API requests for other services.\"'\n- name: end-user-phone-otp\n  type: otp\n  description: End-user phone verification under Authentication Services (/rest/account/phoneAuthService, then /rest/account/phoneAuthConfirm).\n"
source_yaml_url: https://artifacts.apis.io/ushurinc/authentication/ushurinc-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Customer Experience
- Agentic AI
- Conversational AI
- Automation
- Document Automation
- Healthcare
- Insurance
- Financial Services
---
