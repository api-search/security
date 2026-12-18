---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Diode Computers, Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: Diode Computers, Inc. declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Diode Computers, Inc.
provider_slug: diode-computers-inc
scheme_count: 2
schemes:
- description: '`pcb auth login` signs a user in. Docs: "Authentication is scoped to the resolved endpoint. Authentication for one endpoint does not overwrite tokens for another."'
  name: interactive-login
  source: https://docs.pcb.new/pages/packages
  type: unknown
- description: Run `pcb auth login --service-account` interactively, or import JSON containing `client_id` and `client_secret` (`pcb auth login --service-account --stdin < credentials.json`). For CI, supply DIODE_API_URL, DIODE_CLIENT_ID and DIODE_CLIENT_SECRET through the CI secret store. "PCB renews access tokens automatically."
  env_vars:
  - DIODE_API_URL
  - DIODE_CLIENT_ID
  - DIODE_CLIENT_SECRET
  machine_to_machine: true
  name: service-account
  source: https://docs.pcb.new/pages/quickstart
  type: client-credentials (undocumented flow)
slug: diode-computers-inc-authentication
source_filename: diode-computers-inc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Diode API authentication\ngenerated: '2026-12-15'\nmethod: searched\nsource: https://docs.pcb.new/pages/quickstart\ndocs: https://docs.pcb.new/pages/quickstart\nnote: No OpenAPI exists, so nothing was derived from a contract. Everything here is what the pcb CLI docs say about authenticating to Diode services. The token endpoint and grant type are not documented, and no auth endpoint was called.\nschemes:\n- name: interactive-login\n  type: unknown\n  description: '`pcb auth login` signs a user in. Docs: \"Authentication is scoped to the resolved endpoint. Authentication for one endpoint does not overwrite tokens for another.\"'\n  source: https://docs.pcb.new/pages/packages\n- name: service-account\n  type: client-credentials (undocumented flow)\n  description: 'Run `pcb auth login --service-account` interactively, or import JSON containing `client_id` and `client_secret` (`pcb auth login --service-account --stdin < credentials.json`). For CI, supply DIODE_API_URL, DIODE_CLIENT_ID\
  \ and DIODE_CLIENT_SECRET through the CI secret store. \"PCB renews access tokens automatically.\"'\n  env_vars: [DIODE_API_URL, DIODE_CLIENT_ID, DIODE_CLIENT_SECRET]\n  machine_to_machine: true\n  source: https://docs.pcb.new/pages/quickstart\n"
source_yaml_url: https://artifacts.apis.io/diode-computers-inc/authentication/diode-computers-inc-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Hardware
- Electronics
- Circuit Boards
- PCB Design
- Manufacturing
- Artificial Intelligence
- Developer Tools
---
