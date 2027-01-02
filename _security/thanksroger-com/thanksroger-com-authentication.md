---
anonymous_access: false
api_key_in: []
api_specs:
- filename: thanksroger-com-openapi-generated.yml
  format: yaml
  label: ROGER Developer API
  slug: roger-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanksroger-com/openapi/_ae-authored/thanksroger-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ROGER Authentication
name_suffix: Authentication
oauth_flows: []
overview: ROGER declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ROGER
provider_slug: thanksroger-com
scheme_count: 1
schemes:
- credential: workspace API key
  format: 'Authorization: Bearer YOUR_API_KEY'
  header: Authorization
  in: header
  name: bearer
  provisioning: ROGER Dashboard > workspace Settings > API keys > Create (self-serve on any account)
  scheme: bearer
  type: http
slug: thanksroger-com-authentication
source_filename: thanksroger-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://roger.mintlify.app/api\ndocs: https://roger.mintlify.app/api\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_API_KEY'\n  credential: workspace API key\n  provisioning: ROGER Dashboard > workspace Settings > API keys > Create (self-serve on any account)\nwebhook_verification:\n  type: hmac-sha256\n  headers:\n  - x-roger-signature\n  - x-roger-timestamp\n  docs: https://roger.mintlify.app/webhooks\noauth: false\nnote: No OAuth or scopes are documented for the API; sign-in to the dashboard with Google, Outlook or Apple accounts is an end-user login, not API auth.\n"
source_yaml_url: https://artifacts.apis.io/thanksroger-com/authentication/thanksroger-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- E-Signature
- Contracts
- Contract Management
- Documents
- Webhook
- Startups
---
