---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Standard Machines Authentication
name_suffix: Authentication
oauth_flows: []
overview: Standard Machines declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Standard Machines
provider_slug: standard-machines
scheme_count: 1
schemes:
- description: The hosted grading API requires an API key (FC_API_KEY). The official client sends it as "Authorization Bearer <key>" (https://github.com/standardmachines/frontierchip/blob/main/cli/src/frontierchip/api.py).
  env_var: FC_API_KEY
  name: FC_API_KEY
  scheme: bearer
  type: http
slug: standard-machines-authentication
source_filename: standard-machines-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://github.com/standardmachines/frontierchip#verifier--api-keys\ndocs: https://github.com/standardmachines/frontierchip#verifier--api-keys\nname: Standard Machines authentication\nschemes:\n- name: FC_API_KEY\n  type: http\n  scheme: bearer\n  description: The hosted grading API requires an API key (FC_API_KEY). The official client sends it as \"Authorization Bearer <key>\" (https://github.com/standardmachines/frontierchip/blob/main/cli/src/frontierchip/api.py).\n  env_var: FC_API_KEY\nanonymous_endpoints: [GET /v1/health, GET /v1/meta]\nkey_issuance: Not documented; the README says only that an API key is required.\nnote: No OpenAPI is published, so this is read from the README and the official CLI source, not derived from securitySchemes.\n"
source_yaml_url: https://artifacts.apis.io/standard-machines/authentication/standard-machines-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Chip Design
- Semiconductors
- Electronic Design Automation
- Reinforcement Learning
- Benchmarks
---
