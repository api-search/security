---
anonymous_access: false
api_key_in: []
auth_types: []
description: 'Quilt supports two authentication methods: Interactive Login (OAuth/SSO) and API Keys.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Quilt Data Authentication
name_suffix: Authentication
oauth_flows: []
overview: Quilt Data declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Quilt Data
provider_slug: quilt-data
scheme_count: 2
schemes:
- evidence: Interactive authentication uses OAuth or SSO to authenticate through your web browser.
  how_to_obtain: Run `quilt3.login()` which opens a browser for OAuth/SSO authentication.
  name: Interactive Login
  type: oauth2
- evidence: API keys provide programmatic access to Quilt without requiring browser-based authentication.
  how_to_obtain: Create a key via `quilt3.api_keys.create("my-key")` which returns a key and secret.
  name: API Key
  type: apiKey
slug: quilt-data-authentication
source_filename: quilt-data-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.quilt.bio/quilt-python-sdk/api-reference/authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.quilt.bio/quilt-python-sdk/api-reference/authentication.md\nsources:\n- https://docs.quilt.bio/quilt-python-sdk/api-reference/authentication.md\n- https://docs.quilt.bio/quilt-python-sdk/quickstart.md\ndescription: 'Quilt supports two authentication methods: Interactive Login (OAuth/SSO) and API Keys.'\nschemes:\n- type: oauth2\n  name: Interactive Login\n  evidence: Interactive authentication uses OAuth or SSO to authenticate through your web browser.\n  how_to_obtain: Run `quilt3.login()` which opens a browser for OAuth/SSO authentication.\n- type: apiKey\n  name: API Key\n  evidence: API keys provide programmatic access to Quilt without requiring browser-based authentication.\n  how_to_obtain: Create a key via `quilt3.api_keys.create(\"my-key\")` which returns a key and secret.\ndocs: https://docs.quilt.bio/quilt-python-sdk/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/quilt-data/authentication/quilt-data-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Data Management
- Data Packages
- Life Sciences
- Amazon S3
- Data Versioning
- GraphQL
- MCP
- Python SDK
- Bioinformatics
---
