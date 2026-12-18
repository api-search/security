---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Devyce Authentication
name_suffix: Authentication
oauth_flows: []
overview: Devyce declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Devyce
provider_slug: devyce
scheme_count: 1
schemes:
- companion_identifier: Organisation ID
  description: API key created in the Devyce Portal (API Key tab -> Create API Key) and issued together with the Organisation ID. Keys can be revoked from the same tab. The transport (header or query) is not documented.
  in: null
  issuance: self-service in portal (https://portal.devyce.io/)
  name: null
  quote: You will then be provided an API Key to copy, your Organisation ID to copy, and then once you have done so you can click 'I have copied my API Key' to click 'Done'
  revocation: self-service in portal
  type: apiKey
slug: devyce-authentication
source_filename: devyce-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://support.devyce.com/article/how-to-generate-api-keys-within-the-devyce-portal\ndocs: https://support.devyce.com/article/how-to-generate-api-keys-within-the-devyce-portal\nsummary: >-\n  Devyce's knowledge base documents API keys that customers create and revoke in the Devyce Portal\n  (https://portal.devyce.io/, \"API Key\" tab). Creating a key shows the API key and the Organisation ID to copy.\n  Devyce publishes no API reference or OpenAPI, so the header name, how the key and Organisation ID are sent,\n  and the API base URL are not documented publicly. The features page lists \"API Access\" on the Enhanced plan.\nschemes:\n- type: apiKey\n  name: null\n  in: null\n  description: >-\n    API key created in the Devyce Portal (API Key tab -> Create API Key) and issued together with the\n    Organisation ID. Keys can be revoked from the same tab. The transport (header or query) is not documented.\n  issuance: self-service\
  \ in portal (https://portal.devyce.io/)\n  revocation: self-service in portal\n  companion_identifier: Organisation ID\n  quote: \"You will then be provided an API Key to copy, your Organisation ID to copy, and then once you have done so you can click 'I have copied my API Key' to click 'Done'\"\n"
source_yaml_url: https://artifacts.apis.io/devyce/authentication/devyce-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Telephony
- VoIP
- Business Phone Numbers
- Call Recording
- Artificial Intelligence
- CRM Integration
- Recruitment
---
