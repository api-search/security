---
anonymous_access: false
api_key_in: []
api_specs:
- filename: labcorp-openapi-generated.yml
  format: yaml
  label: Labcorp API
  slug: labcorp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/labcorp/openapi/_ae-authored/labcorp-openapi-generated.yml
auth_types: []
description: Labcorp uses OAuth 2.0 client credentials flow. Clients obtain a Client ID and Client Secret via the Contact Sales button, exchange them for a short‑lived bearer token, and send the token in the Authorization header on each request.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Labcorp Authentication
name_suffix: Authentication
oauth_flows: []
overview: Labcorp declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Labcorp
provider_slug: labcorp
scheme_count: 2
schemes:
- evidence: Request OAuth 2.0 client credentials for your application using the Contact Sales button at the top of the page.
  flows:
  - client_credentials
  how_to_obtain: Use the Contact Sales button to request client credentials (Client ID and Client Secret) after approval.
  name: OAuth 2.0 client credentials
  type: oauth2
- evidence: Exchange your client credentials for a short-lived bearer token and send it on every request.
  header: Authorization
  how_to_obtain: Obtain token by exchanging client credentials at the token endpoint (URL not specified on the page).
  location: header
  name: Bearer token
  type: http-bearer
slug: labcorp-authentication
source_filename: labcorp-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.labcorp.com/getting-started
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.labcorp.com/getting-started\nsources:\n- https://developer.labcorp.com/getting-started\ndescription: Labcorp uses OAuth 2.0 client credentials flow. Clients obtain a Client ID and Client Secret via the Contact Sales button, exchange\n  them for a short‑lived bearer token, and send the token in the Authorization header on each request.\nschemes:\n- type: oauth2\n  name: OAuth 2.0 client credentials\n  evidence: Request OAuth 2.0 client credentials for your application using the Contact Sales button at the top of the page.\n  flows:\n  - client_credentials\n  how_to_obtain: Use the Contact Sales button to request client credentials (Client ID and Client Secret) after approval.\n- type: http-bearer\n  name: Bearer token\n  evidence: Exchange your client credentials for a short-lived bearer token and send it on every request.\n  location: header\n  header: Authorization\n\
  \  how_to_obtain: Obtain token by exchanging client credentials at the token endpoint (URL not specified on the page).\ndocs: https://developer.labcorp.com/getting-started\n"
source_yaml_url: https://artifacts.apis.io/labcorp/authentication/labcorp-authentication.yml
summary_line: 2 schemes
tags:
- Diagnostics
- FHIR
- Fortune 500
- Healthcare
- Laboratory
- Life Sciences
- Genomics
- Oncology
- Precision Medicine
---
