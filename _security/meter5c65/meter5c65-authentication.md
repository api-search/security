---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes as published on the documentation pages.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Meter5c65 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Meter5c65 declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Meter5c65
provider_slug: meter5c65
scheme_count: 1
schemes:
- evidence: The API uses Bearer token authentication. API keys are created in the Dashboard and scoped to the company they belong to.
  header: Authorization
  how_to_obtain: Create an API key in the Dashboard under Settings > Integrations > API keys; the key is shown once and must be copied and stored securely.
  location: header
  name: Bearer
  type: http-bearer
slug: meter5c65-authentication
source_filename: meter5c65-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.meter.com/reference/api/authentication
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.meter.com/reference/api/authentication\nsources:\n- https://docs.meter.com/reference/api/authentication\n- https://docs.meter.com/reference/api/siem/aws-console-setup\ndescription: Authentication schemes as published on the documentation pages.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: The API uses Bearer token authentication. API keys are created in the Dashboard and scoped to the company they belong to.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Dashboard under Settings > Integrations > API keys; the key is shown once and must be copied and stored\n    securely.\nnote: No OAuth2, apiKey, http-basic, jwt, hmac, mtls, or other schemes are documented.\ndocs: https://docs.meter.com/reference/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/meter5c65/authentication/meter5c65-authentication.yml
summary_line: 1 scheme
tags:
- Network Infrastructure
- Enterprise Networking
- Hardware
- Software
- Wi-Fi
- Cellular
- Security
---
