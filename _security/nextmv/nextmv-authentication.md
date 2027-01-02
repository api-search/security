---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nextmv-openapi-generated.yml
  format: yaml
  label: Nextmv API
  slug: nextmv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextmv/openapi/_ae-authored/nextmv-openapi-generated.yml
auth_types: []
description: Authentication methods for Nextmv as documented.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Nextmv Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nextmv declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Nextmv
provider_slug: nextmv
scheme_count: 2
schemes:
- evidence: API keys are used to access the API for Nextmv DecisionOps platform and are required for using Nextmv CLI as well.
  how_to_obtain: API keys are auto‑generated when you create a Nextmv account and can be created per user in the Console under Settings > API Keys.
  name: API Key
  type: apiKey
- evidence: PKCE OAuth2 flow and token storage utilities for Nextmv pkce profiles.
  flows:
  - authorization_code
  how_to_obtain: The OAuth2 client ID is provided in the SDK constant CLIENT_ID and the OIDC discovery document URL (OIDC_DISCOVERY_URL) resolves the authorization and token endpoints.
  name: PKCE OAuth2
  scopes:
  - email
  - openid
  - profile
  type: oauth2
slug: nextmv-authentication
source_filename: nextmv-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.nextmv.io/learn/accounts-security/api-keys/
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.nextmv.io/learn/accounts-security/api-keys/\nsources:\n- https://docs.nextmv.io/learn/accounts-security/api-keys/\n- https://docs.nextmv.io/python-sdk/reference/auth/\n- https://docs.nextmv.io/releases/2025/09/30/new-user-onboarding-flow/\ndescription: Authentication methods for Nextmv as documented.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: API keys are used to access the API for Nextmv DecisionOps platform and are required for using Nextmv CLI as well.\n  how_to_obtain: API keys are auto‑generated when you create a Nextmv account and can be created per user in the Console under Settings > API\n    Keys.\n- type: oauth2\n  name: PKCE OAuth2\n  evidence: PKCE OAuth2 flow and token storage utilities for Nextmv pkce profiles.\n  flows:\n  - authorization_code\n  scopes:\n  - email\n  - openid\n  - profile\n  how_to_obtain: The OAuth2 client ID is provided\
  \ in the SDK constant CLIENT_ID and the OIDC discovery document URL (OIDC_DISCOVERY_URL) resolves\n    the authorization and token endpoints.\ndocs: https://docs.nextmv.io/learn/accounts-security/api-keys/\n"
source_yaml_url: https://artifacts.apis.io/nextmv/authentication/nextmv-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Optimization
- Decision Intelligence
- SDK
---
