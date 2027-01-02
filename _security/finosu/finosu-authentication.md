---
anonymous_access: false
api_key_in: []
api_specs:
- filename: finosu-openapi-generated.yml
  format: yaml
  label: Finosu API
  slug: finosu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finosu/openapi/_ae-authored/finosu-openapi-generated.yml
auth_types: []
description: Authentication schemes for Finosu API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Finosu Authentication
name_suffix: Authentication
oauth_flows: []
overview: Finosu declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Finosu
provider_slug: finosu
scheme_count: 1
schemes:
- evidence: Finosu uses the `X-API-Key` header to authenticate requests and identify your company.
  header: X-API-Key
  how_to_obtain: Obtain the key from your Finosu contact and set it in the environment variable FINOSU_API_KEY.
  location: header
  name: API Key
  type: apiKey
slug: finosu-authentication
source_filename: finosu-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.finosu.com/concepts.md
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.finosu.com/concepts.md\nsources:\n- https://docs.finosu.com/concepts.md\n- https://docs.finosu.com/api-reference/webhooks/quickstart.md\ndescription: Authentication schemes for Finosu API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Finosu uses the `X-API-Key` header to authenticate requests and identify your company.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Obtain the key from your Finosu contact and set it in the environment variable FINOSU_API_KEY.\nnote: No OAuth2, HTTP Bearer, HTTP Basic, JWT, HMAC, mTLS, or other schemes are documented.\ndocs: https://docs.finosu.com/concepts.md\n"
source_yaml_url: https://artifacts.apis.io/finosu/authentication/finosu-authentication.yml
summary_line: 1 scheme
tags:
- Servicing
- Collection
- Payments
- Compliance
- Artificial Intelligence
- Loan Management
---
