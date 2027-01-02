---
anonymous_access: false
api_key_in: []
api_specs:
- filename: partisia-openapi-generated.yml
  format: yaml
  label: Partisia API
  slug: partisia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partisia/openapi/_ae-authored/partisia-openapi-generated.yml
auth_types: []
description: Authentication methods for Partisia services
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Partisia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Partisia declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Partisia
provider_slug: partisia
scheme_count: 1
schemes:
- evidence: Those endpoints are authenticated with an API key, presented as a bearer token.
  header: Authorization
  how_to_obtain: Generated via admin endpoints; shown once in the response.
  location: header
  name: API Key
  type: http-bearer
slug: partisia-authentication
source_filename: partisia-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.partisia.com/decentralized-identity/issue/oauth-integration.html
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.partisia.com/decentralized-identity/issue/oauth-integration.html\nsources:\n- https://docs.partisia.com/decentralized-identity/issue/oauth-integration.html\n- https://docs.partisia.com/decentralized-identity/deploy-and-operate/api-keys.html\n- https://docs.partisia.com/decentralized-identity/issue/credential-configurations.html\n- https://docs.partisia.com/decentralized-identity/verify/altid.html\ndescription: Authentication methods for Partisia services\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: Those endpoints are authenticated with an API key, presented as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Generated via admin endpoints; shown once in the response.\ndocs: https://docs.partisia.com/decentralized-identity/issue/oauth-integration.html\n"
source_yaml_url: https://artifacts.apis.io/partisia/authentication/partisia-authentication.yml
summary_line: 1 scheme
tags:
- Decentralized Identity
- Digital Credentials
- Workforce Access
- Age Verification
- Credential APIs
---
