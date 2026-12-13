---
anonymous_access: false
api_key_in: []
api_specs:
- filename: filesokay-com-openapi-generated.yml
  format: yaml
  label: FilesOkay API
  slug: filesokay-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filesokay-com/openapi/_ae-authored/filesokay-com-openapi-generated.yml
auth_types: []
description: Authentication with API Keys
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: FilesOkay Authentication
name_suffix: Authentication
oauth_flows: []
overview: FilesOkay declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: FilesOkay
provider_slug: filesokay-com
scheme_count: 1
schemes:
- evidence: Every call except listing and reading operations needs an API key. Send it as a Bearer token in the Authorization header.
  header: Authorization
  how_to_obtain: Create a key in Workspace Settings → API keys. The key is shown once and must be stored safely.
  location: header
  name: API key
  type: apiKey
slug: filesokay-com-authentication
source_filename: filesokay-com-authentication.yml
source_heading: Authentication Profile
source_url: https://filesokay.com/en/docs/authentication
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://filesokay.com/en/docs/authentication\nsources:\n- https://filesokay.com/en/docs/authentication\n- https://filesokay.com/en/docs/quickstart\ndescription: Authentication with API Keys\nschemes:\n- type: apiKey\n  name: API key\n  evidence: Every call except listing and reading operations needs an API key. Send it as a Bearer token in the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in Workspace Settings → API keys. The key is shown once and must be stored safely.\ndocs: https://filesokay.com/en/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/filesokay-com/authentication/filesokay-com-authentication.yml
summary_line: 1 scheme
tags:
- File Conversion
- Compression
- Video Processing
- Cloud
---
