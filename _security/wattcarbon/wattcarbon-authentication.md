---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for WattCarbon API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: WattCarbon Authentication
name_suffix: Authentication
oauth_flows: []
overview: WattCarbon declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: WattCarbon
provider_slug: wattcarbon
scheme_count: 1
schemes:
- evidence: Send your API key directly as a bearer credential.
  header: Authorization
  how_to_obtain: Create an API key under Settings → Access → API keys in the web app; the key is shown once at creation.
  location: header
  name: Bearer
  type: http-bearer
slug: wattcarbon-authentication
source_filename: wattcarbon-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.wattcarbon.com/data-onboarding/onboarding-guide/
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.wattcarbon.com/data-onboarding/onboarding-guide/\nsources:\n- https://docs.wattcarbon.com/data-onboarding/onboarding-guide/\n- https://docs.wattcarbon.com/data-onboarding/examples/building-behind-the-meter/\ndescription: Authentication for WattCarbon API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Send your API key directly as a bearer credential.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key under Settings → Access → API keys in the web app; the key is shown once at creation.\nnote: No OAuth2, apiKey, or other authentication schemes are documented.\ndocs: https://docs.wattcarbon.com/data-onboarding/onboarding-guide/\n"
source_yaml_url: https://artifacts.apis.io/wattcarbon/authentication/wattcarbon-authentication.yml
summary_line: 1 scheme
tags:
- Energy
- Sustainability
- Distributed Energy
- Marketplace
- Carbon
---
