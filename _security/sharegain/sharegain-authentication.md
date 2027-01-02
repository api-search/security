---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sharegain-openapi-generated.yml
  format: yaml
  label: Sharegain API
  slug: sharegain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharegain/openapi/_ae-authored/sharegain-openapi-generated.yml
auth_types: []
description: Sharegain uses a simple API key authentication.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sharegain Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sharegain declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sharegain
provider_slug: sharegain
scheme_count: 1
schemes:
- evidence: Send the key in the X-SG-Authorization header on every request.
  header: X-SG-Authorization
  how_to_obtain: Copy the Live API key from the API access tab after approval.
  location: header
  name: API Key
  type: apiKey
slug: sharegain-authentication
source_filename: sharegain-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.sharegain.com/getting-started.html
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.sharegain.com/getting-started.html\nsources:\n- https://docs.sharegain.com/getting-started.html\ndescription: Sharegain uses a simple API key authentication.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Send the key in the X-SG-Authorization header on every request.\n  location: header\n  header: X-SG-Authorization\n  how_to_obtain: Copy the Live API key from the API access tab after approval.\ndocs: https://docs.sharegain.com/getting-started.html\n"
source_yaml_url: https://artifacts.apis.io/sharegain/authentication/sharegain-authentication.yml
summary_line: 1 scheme
tags:
- Securities Lending
- Broker Services
- Wealth Management
- Asset Management
- Private Banking
- FinTech Platform
---
