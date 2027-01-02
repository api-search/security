---
anonymous_access: true
api_key_in: []
api_specs:
- filename: subsets-opendsr-api-openapi.yml
  format: yaml
  label: Subsets Opendsr API
  slug: subsets-opendsr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subsets/openapi/subsets-opendsr-api-openapi.yml
- filename: subsets-resources-api-openapi.yml
  format: yaml
  label: Subsets Resources API
  slug: subsets-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subsets/openapi/subsets-resources-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Subsets Authentication
name_suffix: Authentication
oauth_flows: []
overview: Subsets declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Subsets
provider_slug: subsets
scheme_count: 2
schemes:
- applies_to:
  - Subsets Public Catalog API
  - Subsets Public Documentation MCP
  evidence: https://www.subsets.com/subsets-admin/developers
  name: none
  note: The developer page states these endpoints require no account.
  type: none
- applies_to:
  - Subsets OpenDSR API
  audience: https://api.subsets.ai
  evidence: https://docs.subsets.com/Data%20Compliance/OpenDSR
  flow: clientCredentials
  header: 'Authorization: Bearer <token>'
  name: opendsr-bearer
  provisioning: Subsets provisions a client_id and client_secret per organization; contact your Subsets account manager.
  token_lifetime: Tokens are short-lived; request a new one when it expires.
  token_url: https://auth.subsets.ai/oauth/token
  type: oauth2
slug: subsets-authentication
source_filename: subsets-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.subsets.com/Data%20Compliance/OpenDSR\ndocs: https://docs.subsets.com/Data%20Compliance/OpenDSR\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - Subsets Public Catalog API\n  - Subsets Public Documentation MCP\n  evidence: https://www.subsets.com/subsets-admin/developers\n  note: The developer page states these endpoints require no account.\n- name: opendsr-bearer\n  type: oauth2\n  flow: clientCredentials\n  token_url: https://auth.subsets.ai/oauth/token\n  audience: https://api.subsets.ai\n  header: 'Authorization: Bearer <token>'\n  applies_to:\n  - Subsets OpenDSR API\n  provisioning: Subsets provisions a client_id and client_secret per organization; contact your Subsets account\n    manager.\n  token_lifetime: Tokens are short-lived; request a new one when it expires.\n  evidence: https://docs.subsets.com/Data%20Compliance/OpenDSR\nplatform_login:\n  docs: https://docs.subsets.com/Authentication\n\
  \  provider: Auth0\n  methods:\n  - Email + Password (invitation)\n  - Google OAuth\n  - Microsoft OAuth (Azure AD tenant)\n  note: Interactive login to the Subsets web app, not an API credential.\n"
source_yaml_url: https://artifacts.apis.io/subsets/authentication/subsets-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Subscription
- Retention
- Churn Prediction
- Experimentation
- Marketing Automation
- Privacy
- MCP
---
