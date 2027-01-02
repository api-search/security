---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication using Web API Keys and OAuth are supported.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Valve Authentication
name_suffix: Authentication
oauth_flows: []
overview: Valve declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Valve
provider_slug: valve
scheme_count: 2
schemes:
- evidence: Authentication using Web API Keys
  location: query
  name: Web API Key
  type: apiKey
- evidence: OAuth
  name: OAuth
  type: oauth2
slug: valve-authentication
source_filename: valve-authentication.yml
source_heading: Authentication Profile
source_url: https://partner.steamgames.com/doc/features/auth
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://partner.steamgames.com/doc/features/auth\nsources:\n- https://partner.steamgames.com/doc/features/auth\n- https://partner.steamgames.com/doc/gettingstarted\n- https://partner.steamgames.com/doc/gettingstarted/onboarding\n- https://partner.steamgames.com/doc/gettingstarted/faq\ndescription: Authentication using Web API Keys and OAuth are supported.\nschemes:\n- type: apiKey\n  name: Web API Key\n  evidence: Authentication using Web API Keys\n  location: query\n- type: oauth2\n  name: OAuth\n  evidence: OAuth\ndocs: https://partner.steamgames.com/doc/features/auth\n"
source_yaml_url: https://artifacts.apis.io/valve/authentication/valve-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Gaming
- Software
- Digital Distribution
- Hardware
---
