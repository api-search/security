---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authenticate with an API key passed as a bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sessy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sessy declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sessy
provider_slug: sessy-do
scheme_count: 1
schemes:
- evidence: Pass it as a bearer token. The dashboard also shows these setup instructions pre-filled with your endpoint.
  header: Authorization
  how_to_obtain: Create a key under API keys in the dashboard (app.sessy.do/api_keys on hosted).
  location: header
  name: API key
  type: http-bearer
slug: sessy-do-authentication
source_filename: sessy-do-authentication.yml
source_heading: Authentication Profile
source_url: https://sessy.do/docs/aws-ses-setup
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sessy.do/docs/aws-ses-setup\nsources:\n- https://sessy.do/docs/aws-ses-setup\n- https://sessy.do/docs/mcp\ndescription: Authenticate with an API key passed as a bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: Pass it as a bearer token. The dashboard also shows these setup instructions pre-filled with your endpoint.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key under API keys in the dashboard (app.sessy.do/api_keys on hosted).\ndocs: https://sessy.do/docs/aws-ses-setup\n"
source_yaml_url: https://artifacts.apis.io/sessy-do/authentication/sessy-do-authentication.yml
summary_line: 1 scheme
tags:
- Email
- Observability
- Open Source
- Amazon Web Services
- SES
---
