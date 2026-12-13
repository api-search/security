---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods as described on Lucidity pages.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Lucidity Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lucidity declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Lucidity
provider_slug: lucidity
scheme_count: 1
schemes:
- evidence: they will log in using their current username and password
  header: Authorization
  how_to_obtain: Provide username and password credentials.
  location: header
  name: Username and Password
  type: http-basic
slug: lucidity-authentication
source_filename: lucidity-authentication.yml
source_heading: Authentication Profile
source_url: https://www.lucidity.io/news/two-factor-authentication
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.lucidity.io/news/two-factor-authentication\nsources:\n- https://www.lucidity.io/news/two-factor-authentication\n- https://www.lucidity.io/onboarding-packages-enterprise\ndescription: Authentication methods as described on Lucidity pages.\nschemes:\n- type: http-basic\n  name: Username and Password\n  evidence: they will log in using their current username and password\n  location: header\n  header: Authorization\n  how_to_obtain: Provide username and password credentials.\nnote: No OAuth2, API key, bearer token, or other authentication schemes were found on the provided pages.\ndocs: https://www.lucidity.io/news/two-factor-authentication\n"
source_yaml_url: https://artifacts.apis.io/lucidity/authentication/lucidity-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Health
- Safety
- Software
- Software-as-a-Service
---
