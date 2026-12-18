---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Dream Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dream Labs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Dream Labs
provider_slug: dream-labs
scheme_count: 1
schemes:
- failure: DA-1000 UNAUTHORIZED (reasons missing, unknown_key, disabled, over_cap, not_entitled, region_not_supported), raised as DreamAuthError
  issued_at: platform.dreamlabs.ai (API keys page)
  name: API key
  note: The docs describe the key only through the Python client; the wire header is not documented. No OAuth scopes are published.
  supplied_via:
  - api_key argument to dream.init / DreamClient
  - DREAM_API_KEY environment variable
  - ~/.dreamlabs/credentials file (written by the platform's install step, chmod 600)
  type: apiKey
slug: dream-labs-authentication
source_filename: dream-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://dev.docs.dreamlabs.ai/reference/errors/codes/\ndocs: https://dev.docs.dreamlabs.ai/install/\nname: Dream Labs authentication\nschemes:\n- type: apiKey\n  name: API key\n  issued_at: platform.dreamlabs.ai (API keys page)\n  supplied_via:\n  - api_key argument to dream.init / DreamClient\n  - DREAM_API_KEY environment variable\n  - ~/.dreamlabs/credentials file (written by the platform's install step, chmod 600)\n  failure: DA-1000 UNAUTHORIZED (reasons missing, unknown_key, disabled, over_cap, not_entitled, region_not_supported), raised as DreamAuthError\n  note: The docs describe the key only through the Python client; the wire header is not documented. No OAuth scopes are published.\nsee_also:\n- https://dev.docs.dreamlabs.ai/reference/errors/codes/\n"
source_yaml_url: https://artifacts.apis.io/dream-labs/authentication/dream-labs-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Robotics
- Artificial Intelligence
- Robot Foundation Models
- Machine Learning
- Fine-Tuning
- Embodied AI
---
