---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pyloapp-com-openapi-generated.yml
  format: yaml
  label: pylo API
  slug: pyloapp-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pyloapp-com/openapi/_ae-authored/pyloapp-com-openapi-generated.yml
auth_types: []
description: Authentication methods for Pylo as documented.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: pylo Authentication
name_suffix: Authentication
oauth_flows: []
overview: pylo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: pylo
provider_slug: pyloapp-com
scheme_count: 1
schemes:
- evidence: 'Send the token in the pylo-api-key header:'
  header: pylo-api-key
  how_to_obtain: Create an API token via the admin panel (Settings > API Tokens) or via the createPyloApiKey GraphQL mutation; the token is shown once and must be stored securely.
  location: header
  name: pylo-api-key
  type: apiKey
slug: pyloapp-com-authentication
source_filename: pyloapp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.pyloapp.com/authentication/api-tokens
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.pyloapp.com/authentication/api-tokens\nsources:\n- https://docs.pyloapp.com/authentication/api-tokens\n- https://docs.pyloapp.com/authentication/login-and-logout\n- https://docs.pyloapp.com/authentication/nextjs-setup\n- https://docs.pyloapp.com/authentication/overview\ndescription: Authentication methods for Pylo as documented.\nschemes:\n- type: apiKey\n  name: pylo-api-key\n  evidence: 'Send the token in the pylo-api-key header:'\n  location: header\n  header: pylo-api-key\n  how_to_obtain: Create an API token via the admin panel (Settings > API Tokens) or via the createPyloApiKey GraphQL mutation; the token is shown\n    once and must be stored securely.\ndocs: https://docs.pyloapp.com/authentication/api-tokens\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/pyloapp-com/authentication/pyloapp-com-authentication.yml
summary_line: 1 scheme
tags:
- BaaS
- Backend
- Platform
- Developers
---
