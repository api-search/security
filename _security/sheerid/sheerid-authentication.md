---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for SheerID
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SheerID Authentication
name_suffix: Authentication
oauth_flows: []
overview: SheerID declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SheerID
provider_slug: sheerid
scheme_count: 1
schemes:
- evidence: 'SheerID uses the OAuth 2.0 Client Credentials grant: your application exchanges a Client ID and Client Secret for a short-lived bearer token, then sends that token as an Authorization: Bearer header on API calls.'
  flows:
  - client_credentials
  how_to_obtain: Obtain a Client ID and Client Secret from MySheerID Access Management, then POST to the token endpoint with grant_type=client_credentials.
  name: OAuth2 Client Credentials
  scopes:
  - verifications:read
  token_url: https://auth.sheerid.com/oauth/token
  type: oauth2
slug: sheerid-authentication
source_filename: sheerid-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.sheerid.com/authentication
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.sheerid.com/authentication\nsources:\n- https://developer.sheerid.com/authentication\n- https://dev.sheerid.com/docs/oAuthSource/oauthRequestSession.html\n- https://dev.sheerid.com/docs/oAuthSource/oauthVerify.html\n- https://developer.sheerid.com/tutorials/api-tokens-detail\ndescription: Authentication schemes for SheerID\nschemes:\n- type: oauth2\n  name: OAuth2 Client Credentials\n  evidence: 'SheerID uses the OAuth 2.0 Client Credentials grant: your application exchanges a Client ID and Client Secret for a short-lived bearer\n    token, then sends that token as an Authorization: Bearer header on API calls.'\n  flows:\n  - client_credentials\n  token_url: https://auth.sheerid.com/oauth/token\n  scopes:\n  - verifications:read\n  how_to_obtain: Obtain a Client ID and Client Secret from MySheerID Access Management, then POST to the token endpoint with grant_type=client_credentials.\n\
  docs: https://developer.sheerid.com/authentication\n"
source_yaml_url: https://artifacts.apis.io/sheerid/authentication/sheerid-authentication.yml
summary_line: 1 scheme
tags:
- Identity Verification
- Audience Data Platform
- Marketing
- Customer Acquisition
- Customer Loyalty
- Offer Protection
- Audience Network
- Affinity Network
---
