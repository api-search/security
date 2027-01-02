---
anonymous_access: false
api_key_in: []
api_specs:
- filename: signalplus-openapi-generated.yml
  format: yaml
  label: SignalPlus API
  slug: signalplus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalplus/openapi/_ae-authored/signalplus-openapi-generated.yml
auth_types: []
description: Authentication methods for SignalPlus APIs
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SignalPlus Authentication
name_suffix: Authentication
oauth_flows: []
overview: SignalPlus declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SignalPlus
provider_slug: signalplus
scheme_count: 1
schemes:
- evidence: 'The request passes the API key distributed by Signalplus through the HTTP Authorization header. Authorization: Bearer apiKey'
  header: Authorization
  location: header
  name: Authorization
  type: http-bearer
slug: signalplus-authentication
source_filename: signalplus-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.signalplus.com/bybit/authentication.html
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.signalplus.com/bybit/authentication.html\nsources:\n- https://docs.signalplus.com/bybit/authentication.html\n- https://docs.signalplus.com/deribit/authentication.html\n- https://docs.signalplus.com/bullish/authentication.html\n- https://docs.signalplus.com/bullish/ws/auth.html\ndescription: Authentication methods for SignalPlus APIs\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'The request passes the API key distributed by Signalplus through the HTTP Authorization header. Authorization: Bearer apiKey'\n  location: header\n  header: Authorization\ndocs: https://docs.signalplus.com/bybit/authentication.html\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/signalplus/authentication/signalplus-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Trading
- Infrastructure
- Fintech
---
