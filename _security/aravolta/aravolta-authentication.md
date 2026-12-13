---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Aravolta Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aravolta declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Aravolta
provider_slug: aravolta
scheme_count: 1
schemes:
- evidence: Keys are sent in the x-api-key header, 600 requests a minute per key.
  header: x-api-key
  in: header
  name: apiKey
  note: Keys are generated in settings, and each one carries its user's permissions.
  type: apiKey
slug: aravolta-authentication
source_filename: aravolta-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://www.aravolta.com/integrations\ndocs: https://www.aravolta.com/integrations\nsummary: API keys are generated in Aravolta settings, inherit the permissions of the user who created them, and are sent in the x-api-key header\n  to the tenant host https://{your-org}.aravolta.app/api. Application sign-in supports SAML SSO (Okta, Microsoft Entra ID, Google Workspace).\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: x-api-key\n  evidence: Keys are sent in the x-api-key header, 600 requests a minute per key.\n  note: Keys are generated in settings, and each one carries its user's permissions.\n"
source_yaml_url: https://artifacts.apis.io/aravolta/authentication/aravolta-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Data Center
- DCIM
- Building Management Systems
- Energy Monitoring
- Infrastructure Monitoring
- GPU
- SCADA
---
