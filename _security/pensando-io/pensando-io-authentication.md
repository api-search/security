---
anonymous_access: false
api_key_in: []
auth_types: []
description: The PSM REST API is served by each customer's self-hosted Policy and Services Manager appliance. Clients log in with a PSM username and password and receive a session token; the published Python bindings also support HTTP basic credentials.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AMD Pensando Authentication
name_suffix: Authentication
oauth_flows: []
overview: AMD Pensando declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AMD Pensando
provider_slug: pensando-io
scheme_count: 2
schemes:
- description: Following successful login, the PSM IP-addr and login token will be stored for the user in `$HOME/.psm/config.json`. There is no need to perform a token refresh. A token is valid for six days. There is no need to perform a logout.
  evidence: https://github.com/pensando/pypi/blob/main/docs/PSMAPI.md
  in: cookie
  name: psm-session-token
  token_lifetime: six days
  type: apiKey
- description: Username and Password credentials are referenced at runtime through the `PSM_USER` and `PSM_PASSWORD` environment variables.
  env_vars:
  - PSM_USER
  - PSM_PASSWORD
  evidence: https://github.com/pensando/pypi/blob/main/src_dss/pensando_dss/psm/configuration.py
  name: psm-basic-credentials
  scheme: basic
  type: http
slug: pensando-io-authentication
source_filename: pensando-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://github.com/pensando/pypi/blob/main/docs/PSMAPI.md\ndocs: https://github.com/pensando/pypi/blob/main/docs/PSMAPI.md\ndescription: The PSM REST API is served by each customer's self-hosted Policy and Services Manager appliance. Clients log in with a PSM username and password and receive a session token; the published Python bindings also support HTTP basic credentials.\nschemes:\n- name: psm-session-token\n  type: apiKey\n  in: cookie\n  description: \"Following successful login, the PSM IP-addr and login token will be stored for the user in `$HOME/.psm/config.json`. There is no need to perform a token refresh. A token is valid for six days. There is no need to perform a logout.\"\n  token_lifetime: six days\n  evidence: https://github.com/pensando/pypi/blob/main/docs/PSMAPI.md\n- name: psm-basic-credentials\n  type: http\n  scheme: basic\n  description: \"Username and Password credentials are referenced at runtime through\
  \ the `PSM_USER` and `PSM_PASSWORD` environment variables.\"\n  env_vars: [PSM_USER, PSM_PASSWORD]\n  evidence: https://github.com/pensando/pypi/blob/main/src_dss/pensando_dss/psm/configuration.py\nauthorization:\n  model: RBAC\n  note: 'Deleting a user or changing RBAC privileges for a user will immediately affect any existing valid token the user might have. The authentication policy itself is managed under /configs/auth/v1/authn-policy.' \n"
source_yaml_url: https://artifacts.apis.io/pensando-io/authentication/pensando-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Data Processing Units
- Networking
- Network Security
- Software Defined Networking
- Data Center
- Policy Management
---
