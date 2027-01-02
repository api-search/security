---
anonymous_access: false
api_key_in: []
auth_types: []
description: Scopable API authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Scopable Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scopable declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Scopable
provider_slug: scopable-io
scheme_count: 1
schemes:
- evidence: Every request sends the key as a bearer token.
  header: Authorization
  how_to_obtain: Create an API key under Settings → API in the Scopable workspace; the key is prefixed with sk_live_ or sk_test_ and is used as a Bearer token.
  location: header
  name: Authorization
  type: http-bearer
slug: scopable-io-authentication
source_filename: scopable-io-authentication.yml
source_heading: Authentication Profile
source_url: https://scopable.io/docs/scopable-api-getting-started
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://scopable.io/docs/scopable-api-getting-started\nsources:\n- https://scopable.io/docs/scopable-api-getting-started\n- https://scopable.io/docs/scopable-mcp-guide\n- https://scopable.io/docs/connectwise-manage-setup\n- https://scopable.io/docs/pax8-setup\ndescription: Scopable API authentication\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: Every request sends the key as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key under Settings → API in the Scopable workspace; the key is prefixed with sk_live_ or sk_test_ and is used as\n    a Bearer token.\ndocs: https://scopable.io/docs/scopable-api-getting-started\n"
source_yaml_url: https://artifacts.apis.io/scopable-io/authentication/scopable-io-authentication.yml
summary_line: 1 scheme
tags:
- MSP Quoting
- vCIO
- AI Services
- GRC
- Integrations
- Automation
- REST API
- Mac App
---
