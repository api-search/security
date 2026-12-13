---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for the HackerOne API as described in the documentation.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: KOHO Authentication
name_suffix: Authentication
oauth_flows: []
overview: KOHO declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: KOHO
provider_slug: koho
scheme_count: 1
schemes:
- evidence: When authenticating to the Hacker API, use your HackerOne username and your API token value.
  header: Authorization
  how_to_obtain: Generate a personal API token via the API Token page in your account settings (Sign in → API Token page → Generate API token).
  location: header
  name: HackerOne API Token
  type: http-basic
slug: koho-authentication
source_filename: koho-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.hackerone.com/en/articles/8410217-two-factor-authentication
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.hackerone.com/en/articles/8410217-two-factor-authentication\nsources:\n- https://docs.hackerone.com/en/articles/8410217-two-factor-authentication\n- https://docs.hackerone.com/en/articles/8505330-two-factor-authentication\n- https://docs.hackerone.com/en/articles/8410331-api-tokens-for-researchers\n- https://docs.hackerone.com/en/articles/8466488-credentials.md\ndescription: Authentication for the HackerOne API as described in the documentation.\nschemes:\n- type: http-basic\n  name: HackerOne API Token\n  evidence: When authenticating to the Hacker API, use your HackerOne username and your API token value.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a personal API token via the API Token page in your account settings (Sign in → API Token page → Generate API token).\ndocs: https://docs.hackerone.com/en/articles/8410217-two-factor-authentication\n"
source_yaml_url: https://artifacts.apis.io/koho/authentication/koho-authentication.yml
summary_line: 1 scheme
tags:
- Financial Services
- Banking
- Canada
- Fintech
- Neobank
- Payments
- Interac
- Consumer-Driven Banking
---
