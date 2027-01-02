---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: YouShift Authentication
name_suffix: Authentication
oauth_flows: []
overview: YouShift declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: YouShift
provider_slug: youshift
scheme_count: 1
schemes:
- description: API key created by a YouShift administrator; can be given an expiry and revoked at any time.
  evidence: An administrator creates a key in YouShift, with an expiry if wanted, and can revoke it at any time.
  name: apiKey
  note: Header name and key format are not published on the public site.
  source: https://youshift.com/scheduling-integrations
  type: apiKey
slug: youshift-authentication
source_filename: youshift-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://youshift.com/scheduling-integrations\ndocs: https://youshift.com/scheduling-integrations\nsummary: The YouShift REST API is authenticated with API keys that organization administrators create in YouShift,\n  optionally with an expiry, and can revoke at any time. The full API reference is not publicly linked.\nschemes:\n- name: apiKey\n  type: apiKey\n  description: API key created by a YouShift administrator; can be given an expiry and revoked at any time.\n  evidence: An administrator creates a key in YouShift, with an expiry if wanted, and can revoke it at any time.\n  source: https://youshift.com/scheduling-integrations\n  note: Header name and key format are not published on the public site.\nwebhook_signing:\n  algorithm: HMAC-SHA256\n  evidence: Every delivery carries an ID, a timestamp and an HMAC-SHA256 signature computed with a secret only you\n    and YouShift hold. Secrets can be rotated at any time.\n  source:\
  \ https://youshift.com/scheduling-integrations\nuser_sign_in:\n  note: Product sign-in (not API auth)\n  evidence: Google and Salesforce sign-in, organization-wide two-factor authentication\n  source: https://youshift.com/scheduling-integrations\n"
source_yaml_url: https://artifacts.apis.io/youshift/authentication/youshift-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Healthcare
- Scheduling
- Workforce Management
- Physician Scheduling
- Payroll
- Credentialing
- Webhook
---
