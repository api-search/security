---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Partcl Authentication
name_suffix: Authentication
oauth_flows: []
overview: Partcl declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Partcl
provider_slug: partcl
scheme_count: 3
schemes:
- applies_to: https://api.partcl.com (licensing, metering and billing service)
  detail: 'Cloud-metered / enrolled boson builds: "Each session authenticates with your organization''s API key and talks to https://api.partcl.com ." Header name and key format are not publicly documented.'
  name: organization-api-key
  source: https://partcl.com/privacy
  type: apiKey
- applies_to: customer portal https://api.partcl.com
  detail: Portal sign-in page offers "Sign in with Microsoft" (MSAL browser library) and an emailed sign-in link.
  name: portal-microsoft-sign-in
  source: https://api.partcl.com/
  type: oauth2
- applies_to: customer portal https://api.partcl.com
  detail: '"Use an API token instead. For service accounts or scripted access. Run gcloud auth print-identity-token and paste" (portal sign-in page). Unauthenticated requests to the host answer 401 {"error":"unauthorized: missing or malformed Authorization header"}.'
  name: portal-identity-token
  scheme: bearer
  source: https://api.partcl.com/
  type: http
slug: partcl-authentication
source_filename: partcl-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://partcl.com/privacy\n- https://api.partcl.com/\ndocs: https://partcl.com/privacy\nschemes:\n- name: organization-api-key\n  type: apiKey\n  applies_to: https://api.partcl.com (licensing, metering and billing service)\n  detail: 'Cloud-metered / enrolled boson builds: \"Each session authenticates with your organization''s\n    API key and talks to https://api.partcl.com .\" Header name and key format are not publicly documented.'\n  source: https://partcl.com/privacy\n- name: portal-microsoft-sign-in\n  type: oauth2\n  applies_to: customer portal https://api.partcl.com\n  detail: Portal sign-in page offers \"Sign in with Microsoft\" (MSAL browser library) and an emailed sign-in\n    link.\n  source: https://api.partcl.com/\n- name: portal-identity-token\n  type: http\n  scheme: bearer\n  applies_to: customer portal https://api.partcl.com\n  detail: '\"Use an API token instead. For service accounts or scripted access.\
  \ Run gcloud auth print-identity-token\n    and paste\" (portal sign-in page). Unauthenticated requests to the host answer 401 {\"error\":\"unauthorized:\n    missing or malformed Authorization header\"}.'\n  source: https://api.partcl.com/\nsummary: Partcl operates a customer-only licensing and billing service at api.partcl.com; there is no\n  public developer API. Every path other than the portal shell answers 401 without an Authorization header.\n"
source_yaml_url: https://artifacts.apis.io/partcl/authentication/partcl-authentication.yml
summary_line: 3 schemes
tags:
- Company
- EDA
- Chip Design
- Semiconductors
- GPU Computing
- Static Timing Analysis
- Agent Skills
---
