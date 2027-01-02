---
anonymous_access: false
api_key_in: []
api_specs:
- filename: peony-openapi-generated.yml
  format: yaml
  label: Peony API
  slug: peony-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peony/openapi/_ae-authored/peony-openapi-generated.yml
auth_types: []
description: Peony's public REST API uses scoped API keys sent as a bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Peony Authentication
name_suffix: Authentication
oauth_flows: []
overview: Peony declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Peony
provider_slug: peony
scheme_count: 1
schemes:
- evidence: Send requests with the key as a bearer token.
  header: Authorization
  how_to_obtain: Create an API key in Peony after API access is enabled for your workspace.
  location: header
  name: API key
  type: http-bearer
slug: peony-authentication
source_filename: peony-authentication.yml
source_heading: Authentication Profile
source_url: https://www.peony.ink/features/2fa
source_yaml: "generated: '2026-12-13'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.peony.ink/features/2fa\nsources:\n- https://www.peony.ink/features/2fa\n- https://www.peony.ink/docs/changelog/peony-launches-public-api\n- https://www.peony.ink/docs/changelog/peony-product-updates-august-2026\n- https://www.peony.ink/blog/letter-of-intent-seller-checklist\ndescription: Peony's public REST API uses scoped API keys sent as a bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: Send requests with the key as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Peony after API access is enabled for your workspace.\ndocs: https://www.peony.ink/features/2fa\n"
source_yaml_url: https://artifacts.apis.io/peony/authentication/peony-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Virtual Data Room
- Document Sharing
- Due Diligence
- Mergers and Acquisitions
- Document Security
- E-Signature
- Software-as-a-Service
---
