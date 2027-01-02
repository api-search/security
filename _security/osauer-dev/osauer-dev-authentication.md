---
anonymous_access: false
api_key_in: []
api_specs:
- filename: osauer-dev-openapi-generated.yml
  format: yaml
  label: Canary for IBKR API
  slug: osauer-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osauer-dev/openapi/_ae-authored/osauer-dev-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: none
name: Canary for IBKR Authentication
name_suffix: Authentication
oauth_flows: []
overview: Canary for IBKR declares 0 security scheme(s) across its OpenAPI definitions.
provider_name: Canary for IBKR
provider_slug: osauer-dev
scheme_count: 0
schemes: []
slug: osauer-dev-authentication
source_filename: osauer-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: 'generated: ''2026-12-24''

  method: none

  source: https://osauer.dev/canary/docs/start/install.html

  name: Canary for IBKR authentication

  schemes: []

  note: ''No network API authentication scheme exists: Canary is a local binary that connects to the user''''s own logged-in IB Gateway or TWS on the same machine (ports 4001/4002/7496/7497, API client 15), and the MCP server runs over stdio. No config file or credential is needed for canary status. Broker reporting uses an IBKR Activity Flex Query token stored locally (https://osauer.dev/canary/docs/start/reporting.html); the paired phone app uses device pairing (https://osauer.dev/canary/docs/operate/app.html).''

  '
source_yaml_url: https://artifacts.apis.io/osauer-dev/authentication/osauer-dev-authentication.yml
summary_line: 0 schemes
tags:
- Company
- MCP
- Interactive Brokers
- Trading
- Risk Management
- Go
- CLI
- Open Source
- Brokerage
---
