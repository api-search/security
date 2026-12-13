---
anonymous_access: false
api_key_in: []
api_specs:
- filename: emplifi-openapi-generated.yml
  format: yaml
  label: Emplifi API
  slug: emplifi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emplifi/openapi/_ae-authored/emplifi-openapi-generated.yml
auth_types: []
description: Emplifi uses OAuth 2.0 Bearer tokens for API access. The primary API access token is obtained via the OAuth token endpoint.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Emplifi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Emplifi declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Emplifi
provider_slug: emplifi
scheme_count: 1
schemes:
- evidence: 'To obtain a primary API access token, submit a POST request to the `/oauth2/token` endpoint with the following request body:'
  flows:
  - client_credentials
  how_to_obtain: Submit a POST request to the `/oauth2/token` endpoint with `client_id`, `client_secret`, and `grant_type=client_credentials`.
  name: primary API access token
  token_url: /oauth2/token
  type: oauth2
slug: emplifi-authentication
source_filename: emplifi-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.emplifi.io/platform/latest/home/authentication.md
source_yaml: "generated: '2026-12-01'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.emplifi.io/platform/latest/home/authentication.md\nsources:\n- https://docs.emplifi.io/platform/latest/home/authentication.md\n- https://docs.emplifi.io/platform/latest/home/two-factor-authentication-2fa-guide.md\n- https://docs.emplifi.io/platform/latest/home/managing-api-access-tokens.md\n- https://docs.emplifi.io/platform/latest/home/collaboration-posts-setup-for-better-analytics.md\ndescription: Emplifi uses OAuth 2.0 Bearer tokens for API access. The primary API access token is obtained via the OAuth token endpoint.\nschemes:\n- type: oauth2\n  name: primary API access token\n  evidence: 'To obtain a primary API access token, submit a POST request to the `/oauth2/token` endpoint with the following request body:'\n  flows:\n  - client_credentials\n  token_url: /oauth2/token\n  how_to_obtain: Submit a POST request to the `/oauth2/token` endpoint with `client_id`,\
  \ `client_secret`, and `grant_type=client_credentials`.\ndocs: https://docs.emplifi.io/platform/latest/home/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/emplifi/authentication/emplifi-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Social Media
- Customer Experience
- Artificial Intelligence
- Marketing
---
