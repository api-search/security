---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Epsilab Authentication
name_suffix: Authentication
oauth_flows: []
overview: Epsilab declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Epsilab
provider_slug: epsilab
scheme_count: 1
schemes:
- credential_resolution:
  - Explicit api_key= constructor argument
  - EPSILAB_API_KEY environment variable
  - ~/.epsilab/credentials.json (set by `epsilab login`)
  description: 'API key sent as "Authorization: Bearer <key>" (epsilab/client.py). Keys are created in the dashboard at app.epsilab.com under Settings > API Keys (CLI login help text).'
  name: apiKeyBearer
  scheme: bearer
  type: http
slug: epsilab-authentication
source_filename: epsilab-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://pypi.org/project/epsilab/\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  description: 'API key sent as \"Authorization: Bearer <key>\" (epsilab/client.py). Keys are created in the dashboard at app.epsilab.com under Settings > API Keys (CLI login help text).'\n  credential_resolution:\n  - Explicit api_key= constructor argument\n  - EPSILAB_API_KEY environment variable\n  - ~/.epsilab/credentials.json (set by `epsilab login`)\ndocs: https://pypi.org/project/epsilab/\nnote: Epsilab publishes no OpenAPI and no API reference site; this profile is read from the README and source of the official Python SDK. OAuth is not documented.\n"
source_yaml_url: https://artifacts.apis.io/epsilab/authentication/epsilab-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Reinforcement Learning
- Training Data
- Machine Learning
- Y Combinator
---
