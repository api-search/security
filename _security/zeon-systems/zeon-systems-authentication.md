---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Zeon Systems Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zeon Systems declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Zeon Systems
provider_slug: zeon-systems
scheme_count: 2
schemes:
- docs: https://readme.zeonsystems.app/docs/api-tokens
  env_var: ZEON_API_TOKEN
  expiry: 90 days (page-created); 1 to 365 days (zeon auth login --expires-in-days)
  in: unknown
  name: api-token
  revocation: https://zeonsystems.app/account/api-tokens
  scopes: none
  type: apiKey
- docs: https://readme.zeonsystems.app/docs/signing-in
  name: browser-session
  note: Web app at https://zeonsystems.app; CLI can print single-use login links valid 5 minutes (zeon app).
  type: session
slug: zeon-systems-authentication
source_filename: zeon-systems-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://readme.zeonsystems.app/docs/api-tokens\ndocs: https://readme.zeonsystems.app/docs/signing-in\nsummary: The zeon CLI and scripts authenticate with long-lived personal API tokens; the web app uses a browser session.\n  Tokens are created by `zeon auth login` (browser flow listening on localhost:8765) or on\n  https://zeonsystems.app/account/api-tokens, are valid 90 days from the page or 1-365 days via --expires-in-days, are\n  stored only as a hash, and carry no scopes (each has the full access of its account). The HTTP header the CLI sends is\n  not documented.\nschemes:\n- name: api-token\n  type: apiKey\n  in: unknown\n  env_var: ZEON_API_TOKEN\n  scopes: none\n  expiry: 90 days (page-created); 1 to 365 days (zeon auth login --expires-in-days)\n  revocation: https://zeonsystems.app/account/api-tokens\n  docs: https://readme.zeonsystems.app/docs/api-tokens\n- name: browser-session\n  type: session\n  note: Web app at\
  \ https://zeonsystems.app; CLI can print single-use login links valid 5 minutes (zeon app).\n  docs: https://readme.zeonsystems.app/docs/signing-in\n"
source_yaml_url: https://artifacts.apis.io/zeon-systems/authentication/zeon-systems-authentication.yml
summary_line: 2 schemes
tags:
- Robotics
- Lab Automation
- Scientific Automation
- Artificial Intelligence
- Scientific Research
- CLI
- Agent Skills
---
