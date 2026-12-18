---
anonymous_access: false
api_key_in: []
auth_types:
- token
- github-app
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Daisytuner Authentication
name_suffix: Authentication
oauth_flows: []
overview: Daisytuner secures its APIs with token and github-app across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Daisytuner
provider_slug: daisytuner
scheme_count: 3
schemes:
- description: DOCC access token used for DOCC remote tuning. Read from DOCC_JOB_TOKEN / DOCC_ACCESS_TOKEN, and also from ~/.config/docc/token, /var/lib/daisytuner/session and <repo>/.config/docc/token, in that order.
  name: docc-access-token
  source: https://daisy-llm.docs.daisytuner.com/daisy-llm/configuration/environment-variables
  type: token
- description: 'Self-hosted runner registration: when creating a runner in the Daisytuner Dashboard, it shows a long license key that is passed to the downloader''s login script (dist/login.js runner <token-from-dashboard>). The registration is stored in /var/lib/daisytuner.'
  name: runner-registration-token
  source: https://docs.daisytuner.com/self-hosting-runners/install-runner/
  type: token
- description: Daisy Cloud is integrated as a GitHub App; installing the app automatically creates a free account on the platform.
  name: github-app
  source: https://docs.daisytuner.com/getting-started-cloud/install/
  type: github-app
slug: daisytuner-authentication
source_filename: daisytuner-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://daisy-llm.docs.daisytuner.com/daisy-llm/configuration/environment-variables\ndocs: https://daisy-llm.docs.daisytuner.com/daisy-llm/configuration/environment-variables\nsummary:\n  types: [token, github-app]\n  note: 'No OpenAPI contract or API reference is published for api.daisytuner.com, so no securitySchemes\n    exist to derive. This records what the docs say about credentials for Daisytuner services.'\nschemes:\n- name: docc-access-token\n  type: token\n  description: 'DOCC access token used for DOCC remote tuning. Read from DOCC_JOB_TOKEN / DOCC_ACCESS_TOKEN,\n    and also from ~/.config/docc/token, /var/lib/daisytuner/session and <repo>/.config/docc/token, in that order.'\n  source: https://daisy-llm.docs.daisytuner.com/daisy-llm/configuration/environment-variables\n- name: runner-registration-token\n  type: token\n  description: 'Self-hosted runner registration: when creating a runner in the Daisytuner Dashboard,\
  \ it shows\n    a long license key that is passed to the downloader''s login script (dist/login.js runner <token-from-dashboard>).\n    The registration is stored in /var/lib/daisytuner.'\n  source: https://docs.daisytuner.com/self-hosting-runners/install-runner/\n- name: github-app\n  type: github-app\n  description: 'Daisy Cloud is integrated as a GitHub App; installing the app automatically creates a free account\n    on the platform.'\n  source: https://docs.daisytuner.com/getting-started-cloud/install/\n"
source_yaml_url: https://artifacts.apis.io/daisytuner/authentication/daisytuner-authentication.yml
summary_line: token/github-app · 3 schemes
tags:
- Company
- Compilers
- Performance Optimization
- High Performance Computing
- AI Inference
- GPU
- Machine Learning
- Open Source
---
