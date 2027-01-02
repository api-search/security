---
anonymous_access: false
api_key_in: []
auth_types:
- http
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ACAwise Authentication
name_suffix: Authentication
oauth_flows: []
overview: ACAwise secures its APIs with http and apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ACAwise
provider_slug: acawise-com
scheme_count: 2
schemes:
- credentials:
  - App ID
  - Private Key
  - Public Key
  description: Hash Message Authentication Code (HMAC) validation of each message using an App ID with private and public keys issued at sign-up.
  name: hmac-app-keys
  scheme: hmac
  type: http
- description: Per-service-bureau access tokens; each access token activates a service bureau installation.
  name: service-bureau-access-token
  type: apiKey
slug: acawise-com-authentication
source_filename: acawise-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://api.acawise.com/Help\ndocs: https://api.acawise.com/Help\nsummary: The ACAwise API reference states that access is obtained by signing up at developer.acawise.com, receiving an App ID plus private and\n  public keys, adding service bureaus and obtaining their access tokens, then activating each service bureau installation with its access token;\n  message integrity is validated with HMAC.\nschemes:\n- name: hmac-app-keys\n  type: http\n  scheme: hmac\n  description: Hash Message Authentication Code (HMAC) validation of each message using an App ID with private and public keys issued at sign-up.\n  credentials:\n  - App ID\n  - Private Key\n  - Public Key\n- name: service-bureau-access-token\n  type: apiKey\n  description: Per-service-bureau access tokens; each access token activates a service bureau installation.\nonboarding_steps:\n- Sign Up at developer.acawise.com\n- Receive your App ID, as well as Private and Public\
  \ Keys\n- Add Service Bureaus and get their Access Tokens\n- Using each Access Token, activate the Service Bureau Installations\nnote: Header names, signature construction and token lifetimes are not documented on the public reference.\n"
source_yaml_url: https://artifacts.apis.io/acawise-com/authentication/acawise-com-authentication.yml
summary_line: http/apiKey · 2 schemes
tags:
- Company
- ACA Reporting
- Tax
- E-Filing
- IRS
- Payroll
- Employee Benefits
- Compliance
---
