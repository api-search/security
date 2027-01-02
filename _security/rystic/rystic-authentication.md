---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: rystic-faults-api-openapi.yml
  format: yaml
  label: Rystic Faults API
  slug: rystic-faults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rystic/openapi/rystic-faults-api-openapi.yml
- filename: rystic-loopback-api-openapi.yml
  format: yaml
  label: Rystic Loopback API
  slug: rystic-loopback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rystic/openapi/rystic-loopback-api-openapi.yml
- filename: rystic-open-api-openapi.yml
  format: yaml
  label: Rystic Open API
  slug: rystic-open-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rystic/openapi/rystic-open-api-openapi.yml
- filename: rystic-replay-api-openapi.yml
  format: yaml
  label: Rystic Replay API
  slug: rystic-replay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rystic/openapi/rystic-replay-api-openapi.yml
- filename: rystic-scenarios-api-openapi.yml
  format: yaml
  label: Rystic Scenarios API
  slug: rystic-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rystic/openapi/rystic-scenarios-api-openapi.yml
- filename: rystic-signed-api-openapi.yml
  format: yaml
  label: Rystic Signed API
  slug: rystic-signed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rystic/openapi/rystic-signed-api-openapi.yml
- filename: rystic-state-set-api-openapi.yml
  format: yaml
  label: Rystic State Set API
  slug: rystic-state-set-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rystic/openapi/rystic-state-set-api-openapi.yml
- filename: rystic-state-view-api-openapi.yml
  format: yaml
  label: Rystic State View API
  slug: rystic-state-view-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rystic/openapi/rystic-state-view-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Rystic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rystic secures its APIs with apiKey across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Rystic
provider_slug: rystic
scheme_count: 4
schemes:
- description: 'Required only when the simulator was started with `RYSTIC_ADMIN_TOKEN`. A

    browser may send it as the `rystic_admin_token` cookie instead.'
  in: header
  name: adminToken
  parameter: X-Rystic-Admin-Token
  sources:
  - openapi/rystic-control-plane-openapi.yml
  type: apiKey
- description: 'An evaluation worker''s credential (`RYSTIC_EVAL_WORKER_TOKEN`). Reaches only

    `/_rystic/eval/claim`, `/_rystic/eval/complete` and `/_rystic/eval/snapshot`.'
  in: header
  name: workerToken
  parameter: X-Rystic-Worker-Token
  sources:
  - openapi/rystic-control-plane-openapi.yml
  type: apiKey
- description: A Rystic API key (prefixed rys_, created at https://www.rystic.ai/account/api-keys) signs the CLI in (`rystic login rys_...` or the RYSTIC_TOKEN environment variable) and is the credential for docker login registry.rystic.ai; stored in $RYSTIC_HOME/token. Not sent to the simulator control plane.
  name: rysticApiKey
  parameter: RYSTIC_TOKEN
  sources:
  - https://www.rystic.ai/docs/licensing.md
  - https://www.rystic.ai/docs/installation.md
  type: apiKey
- description: Enterprise runs on a signed license file (rystic license activate <file>) instead of an API key, and runs offline.
  name: enterpriseLicense
  sources:
  - https://www.rystic.ai/docs/licensing.md
  type: license-file
slug: rystic-authentication
source_filename: rystic-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: openapi/rystic-control-plane-openapi.yml; https://www.rystic.ai/docs/licensing.md; https://www.rystic.ai/docs/installation.md\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: adminToken\n  type: apiKey\n  in: header\n  parameter: X-Rystic-Admin-Token\n  description: 'Required only when the simulator was started with `RYSTIC_ADMIN_TOKEN`. A\n\n    browser may send it as the `rystic_admin_token` cookie instead.'\n  sources:\n  - openapi/rystic-control-plane-openapi.yml\n- name: workerToken\n  type: apiKey\n  in: header\n  parameter: X-Rystic-Worker-Token\n  description: 'An evaluation worker''s credential (`RYSTIC_EVAL_WORKER_TOKEN`). Reaches only\n\n    `/_rystic/eval/claim`, `/_rystic/eval/complete` and `/_rystic/eval/snapshot`.'\n  sources:\n  - openapi/rystic-control-plane-openapi.yml\n- name: rysticApiKey\n  type: apiKey\n  parameter: RYSTIC_TOKEN\n  description: A Rystic API key (prefixed rys_,\
  \ created at https://www.rystic.ai/account/api-keys) signs the CLI in (`rystic login rys_...` or the RYSTIC_TOKEN environment variable) and is the credential for docker login registry.rystic.ai; stored in $RYSTIC_HOME/token. Not sent to the simulator control plane.\n  sources:\n  - https://www.rystic.ai/docs/licensing.md\n  - https://www.rystic.ai/docs/installation.md\n- name: enterpriseLicense\n  type: license-file\n  description: Enterprise runs on a signed license file (rystic license activate <file>) instead of an API key, and runs offline.\n  sources:\n  - https://www.rystic.ai/docs/licensing.md\ndocs: https://www.rystic.ai/docs/licensing.md\nnon_interactive: Set RYSTIC_TOKEN or run `rystic login rys_...`; the browser sign-in is for interactive installs (see Installation, Without a browser).\n"
source_yaml_url: https://artifacts.apis.io/rystic/authentication/rystic-authentication.yml
summary_line: apiKey · 4 schemes
tags:
- Company
- API Simulation
- Testing
- Mocking
- AI Agents
- Developer Tools
- MCP
---
