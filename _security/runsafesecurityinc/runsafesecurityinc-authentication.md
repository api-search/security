---
anonymous_access: false
api_key_in: []
api_specs:
- filename: runsafesecurityinc-openapi-generated.yml
  format: yaml
  label: RunSafe Security API
  slug: runsafesecurityinc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runsafesecurityinc/openapi/_ae-authored/runsafesecurityinc-openapi-generated.yml
auth_types: []
description: RunSafe Security uses API access tokens that are sent in a custom header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RunSafe Security Authentication
name_suffix: Authentication
oauth_flows: []
overview: RunSafe Security declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: RunSafe Security
provider_slug: runsafesecurityinc
scheme_count: 1
schemes:
- evidence: Send that secret in the X-RunSafe-API header.
  header: X-RunSafe-API
  how_to_obtain: Create a personal or organization access token via Account → API Tokens or Settings → API Tokens, copy the secret when it is shown.
  location: header
  name: API token
  type: apiKey
slug: runsafesecurityinc-authentication
source_filename: runsafesecurityinc-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.runsafesecurity.com/platform/access-tokens/
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.runsafesecurity.com/platform/access-tokens/\nsources:\n- https://docs.runsafesecurity.com/platform/access-tokens/\n- https://docs.runsafesecurity.com/identify/2.10.0/linux-cpp-sbom-quickstart/\n- https://docs.runsafesecurity.com/identify/2.12.0/linux-cpp-sbom-quickstart/\n- https://docs.runsafesecurity.com/identify/2.7.1/linux-cpp-sbom-quickstart/\ndescription: RunSafe Security uses API access tokens that are sent in a custom header.\nschemes:\n- type: apiKey\n  name: API token\n  evidence: Send that secret in the X-RunSafe-API header.\n  location: header\n  header: X-RunSafe-API\n  how_to_obtain: Create a personal or organization access token via Account → API Tokens or Settings → API Tokens, copy the secret when it is\n    shown.\nnote: No OAuth2, HTTP Bearer, HTTP Basic, JWT, HMAC, mTLS, or other authentication schemes are documented on the provided pages.\ndocs:\
  \ https://docs.runsafesecurity.com/platform/access-tokens/\n"
source_yaml_url: https://artifacts.apis.io/runsafesecurityinc/authentication/runsafesecurityinc-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Security
- Embedded
- SBOM
- Compliance
---
