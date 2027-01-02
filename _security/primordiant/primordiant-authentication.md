---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Primordiant Authentication
name_suffix: Authentication
oauth_flows: []
overview: Primordiant declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Primordiant
provider_slug: primordiant
scheme_count: 2
schemes:
- description: Created and revoked by the account holder in the console; stored hashed by Primordiant, which keeps the key prefix, the key name and last-used time. Header name and prefix are not publicly documented.
  evidence:
  - quote: You are responsible for what happens under your account, including anything done with API keys you create. Keep keys secret, do not commit them to source control, and revoke a key from the console as soon as you suspect it has leaked.
    url: https://www.primordiant.com/terms
  - quote: Keys you create are stored hashed; we keep the prefix, the name you gave the key, and when it was last used.
    url: https://www.primordiant.com/privacy
  name: Primordiant API key
  type: apiKey
- description: Accounts sign in to the console with an email link or through Google or Microsoft; the desktop app and API keys are connected to that account.
  evidence:
  - quote: You need an account to use the console, the desktop app, and the API. You can sign in with an email link or through Google or Microsoft.
    url: https://www.primordiant.com/terms
  name: Email link, Google or Microsoft sign-in (console and desktop app, not the API itself)
  type: console-sign-in
slug: primordiant-authentication
source_filename: primordiant-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://www.primordiant.com/terms\ndocs: https://www.primordiant.com/terms\nsummary: The Primordiant API (beta) is reached with API keys a signed-in account holder creates in the account console; console sign-in is by email link or Google / Microsoft. No public API reference documents the header or key format.\nschemes:\n- type: apiKey\n  name: Primordiant API key\n  description: Created and revoked by the account holder in the console; stored hashed by Primordiant, which keeps the key prefix, the key name and last-used time. Header name and prefix are not publicly documented.\n  evidence:\n  - url: https://www.primordiant.com/terms\n    quote: You are responsible for what happens under your account, including anything done with API keys you create. Keep keys secret, do not commit them to source control, and revoke a key from the console as soon as you suspect it has leaked.\n  - url: https://www.primordiant.com/privacy\n \
  \   quote: Keys you create are stored hashed; we keep the prefix, the name you gave the key, and when it was last used.\n- type: console-sign-in\n  name: Email link, Google or Microsoft sign-in (console and desktop app, not the API itself)\n  description: Accounts sign in to the console with an email link or through Google or Microsoft; the desktop app and API keys are connected to that account.\n  evidence:\n  - url: https://www.primordiant.com/terms\n    quote: You need an account to use the console, the desktop app, and the API. You can sign in with an email link or through Google or Microsoft.\n"
source_yaml_url: https://artifacts.apis.io/primordiant/authentication/primordiant-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Robotics
- Scientific Research
- Laboratory Automation
- Artificial Intelligence
- Embodied AI
---
