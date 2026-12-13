---
anonymous_access: false
api_key_in: []
auth_types: []
description: Versusbrief uses an API key that is sent in the Authorization header. Most users do not need a key, but clients that send an Authorization header must create a key on the account page.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Versusbrief Authentication
name_suffix: Authentication
oauth_flows: []
overview: Versusbrief declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Versusbrief
provider_slug: versusbrief-com
scheme_count: 1
schemes:
- evidence: Only needed by clients that send an Authorization header. The key is shown once on the next page.
  header: Authorization
  how_to_obtain: Create a key on the account page; if the email already has an account, a one‑time link is sent for another key.
  location: header
  name: API key
  type: apiKey
slug: versusbrief-com-authentication
source_filename: versusbrief-com-authentication.yml
source_heading: Authentication Profile
source_url: https://versusbrief.com/account
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://versusbrief.com/account\nsources:\n- https://versusbrief.com/account\ndescription: Versusbrief uses an API key that is sent in the Authorization header. Most users do not need a key, but clients that send an Authorization\n  header must create a key on the account page.\nschemes:\n- type: apiKey\n  name: API key\n  evidence: Only needed by clients that send an Authorization header. The key is shown once on the next page.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key on the account page; if the email already has an account, a one‑time link is sent for another key.\ndocs: https://versusbrief.com/account\n"
source_yaml_url: https://artifacts.apis.io/versusbrief-com/authentication/versusbrief-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Marketing
- Pitch
- Automation
- Agency
---
