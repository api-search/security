---
anonymous_access: false
api_key_in: []
auth_types:
- oauth2
- credentials-in-request
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Acceleon Authentication
name_suffix: Authentication
oauth_flows: []
overview: Acceleon secures its APIs with oauth2 and credentials-in-request across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Acceleon
provider_slug: acceleon-com-au
scheme_count: 2
schemes:
- applies_to:
  - ASIC Web API
  - Consumer API
  description: The ASIC and Consumer APIs use OAuth. Post your credentials to the Login endpoint and receive a bearer token to send on every call.
  evidence: grant_type=password
  flow: password
  name: oauth2-password
  token_usage: 'Authorization: Bearer <token>'
  type: oauth2
- applies_to:
  - Verify API
  description: Verify accepts credentials on the request itself.
  name: verify-request-credentials
  type: credentials-in-request
slug: acceleon-com-au-authentication
source_filename: acceleon-com-au-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://www.acceleon.com.au/resources/developers\ndocs: https://www.acceleon.com.au/resources/developers\nsummary:\n  types:\n  - oauth2\n  - credentials-in-request\n  note: The full API reference is issued only to approved developers; this profile is read from the public\n    developer page.\nschemes:\n- name: oauth2-password\n  type: oauth2\n  flow: password\n  applies_to:\n  - ASIC Web API\n  - Consumer API\n  description: The ASIC and Consumer APIs use OAuth. Post your credentials to the Login endpoint and receive\n    a bearer token to send on every call.\n  token_usage: 'Authorization: Bearer <token>'\n  evidence: grant_type=password\n- name: verify-request-credentials\n  type: credentials-in-request\n  applies_to:\n  - Verify API\n  description: Verify accepts credentials on the request itself.\nonboarding: Acceleon services are available to approved businesses. Talk to our team to provision credentials\n  and enable\
  \ the APIs and datasets you need.\ncredential_reuse: Every Acceleon API uses your existing account credentials, so your access rights and\n  download limits carry across from the web app.\n"
source_yaml_url: https://artifacts.apis.io/acceleon-com-au/authentication/acceleon-com-au-authentication.yml
summary_line: oauth2/credentials-in-request · 2 schemes
tags:
- Identity Verification
- Data Enrichment
- Fraud Protection
- ASIC Data
- Company Data
- KYC
- Australia
- Customer Data
---
