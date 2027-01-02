---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for CloudBolt Software API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: CloudBolt Software Authentication
name_suffix: Authentication
oauth_flows: []
overview: CloudBolt Software declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: CloudBolt Software
provider_slug: cloudbolt-software
scheme_count: 1
schemes:
- evidence: Each API key is an OAuth2 service account that authenticates using the client credentials flow.
  how_to_obtain: 'Create an API key in Settings → API Keys to receive a client ID and client secret. Use the client ID and secret to request an access token via the client credentials flow and send the token as "Authorization: Bearer <token>" on each API call.'
  name: API Key
  scopes:
  - reports:read
  - org_config:write
  - cost_config:write
  - reports:write
  type: oauth2
slug: cloudbolt-software-authentication
source_filename: cloudbolt-software-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.cloudbolt.io/docs/cbp/navigating-the-platform/settings/api-keys/
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.cloudbolt.io/docs/cbp/navigating-the-platform/settings/api-keys/\nsources:\n- https://docs.cloudbolt.io/docs/cbp/navigating-the-platform/settings/api-keys/\n- https://docs.cloudbolt.io/docs/onefuse/configure/module-credentials/index.md\n- https://docs.cloudbolt.io/docs/cmp/get-started/complete-initial-setup/index.md\n- https://docs.cloudbolt.io/docs/cbp/getting-started/index.md\ndescription: Authentication schemes for CloudBolt Software API\nschemes:\n- type: oauth2\n  name: API Key\n  evidence: Each API key is an OAuth2 service account that authenticates using the client credentials flow.\n  scopes:\n  - reports:read\n  - org_config:write\n  - cost_config:write\n  - reports:write\n  how_to_obtain: 'Create an API key in Settings → API Keys to receive a client ID and client secret. Use the client ID and secret to request an\n    access token via the client credentials\
  \ flow and send the token as \"Authorization: Bearer <token>\" on each API call.'\ndocs: https://docs.cloudbolt.io/docs/cbp/navigating-the-platform/settings/api-keys/\n"
source_yaml_url: https://artifacts.apis.io/cloudbolt-software/authentication/cloudbolt-software-authentication.yml
summary_line: 1 scheme
tags:
- Cloud Management
- Kubernetes
- Cost Optimization
- Multi-Cloud
- Automation
- Company
---
