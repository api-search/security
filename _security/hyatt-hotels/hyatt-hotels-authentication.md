---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for the HackerOne API uses HTTP Basic authentication with the user's HackerOne username as the username and a personal API token as the password.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Hyatt Hotels Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hyatt Hotels declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Hyatt Hotels
provider_slug: hyatt-hotels
scheme_count: 1
schemes:
- evidence: When authenticating to the Hacker API, use your HackerOne username and your API token value.
  header: Authorization
  how_to_obtain: Generate a personal API token in the API Token page of your HackerOne account settings.
  location: header
  name: HackerOne API token
  type: http-basic
slug: hyatt-hotels-authentication
source_filename: hyatt-hotels-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.hackerone.com/en/articles/8410217-two-factor-authentication.md
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.hackerone.com/en/articles/8410217-two-factor-authentication.md\nsources:\n- https://docs.hackerone.com/en/articles/8410217-two-factor-authentication.md\n- https://docs.hackerone.com/en/articles/8505330-two-factor-authentication.md\n- https://docs.hackerone.com/en/articles/8466488-credentials.md\n- https://docs.hackerone.com/en/articles/8410331-api-tokens-for-researchers.md\ndescription: Authentication for the HackerOne API uses HTTP Basic authentication with the user's HackerOne username as the username and a personal\n  API token as the password.\nschemes:\n- type: http-basic\n  name: HackerOne API token\n  evidence: When authenticating to the Hacker API, use your HackerOne username and your API token value.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a personal API token in the API Token page of your HackerOne account settings.\ndocs: https://docs.hackerone.com/en/articles/8410217-two-factor-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/hyatt-hotels/authentication/hyatt-hotels-authentication.yml
summary_line: 1 scheme
tags:
- Hospitality
- Hotels
- Travel
- Lodging
- Resorts
- Loyalty
- Reservations
- Fortune 1000
---
