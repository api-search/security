---
anonymous_access: false
api_key_in: []
api_specs:
- filename: megido-io-domains-and-profiles-api-openapi.yml
  format: yaml
  label: Megido Domains and profiles API
  slug: megido-io-domains-and-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megido-io/openapi/megido-io-domains-and-profiles-api-openapi.yml
- filename: megido-io-keys-api-openapi.yml
  format: yaml
  label: Megido Keys API
  slug: megido-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megido-io/openapi/megido-io-keys-api-openapi.yml
- filename: megido-io-niches-and-projects-api-openapi.yml
  format: yaml
  label: Megido Niches and projects API
  slug: megido-io-niches-and-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megido-io/openapi/megido-io-niches-and-projects-api-openapi.yml
- filename: megido-io-service-api-openapi.yml
  format: yaml
  label: Megido Service API
  slug: megido-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megido-io/openapi/megido-io-service-api-openapi.yml
- filename: megido-io-tasks-api-openapi.yml
  format: yaml
  label: Megido Tasks API
  slug: megido-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megido-io/openapi/megido-io-tasks-api-openapi.yml
auth_types: []
description: Megido uses an API key sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Megido Authentication
name_suffix: Authentication
oauth_flows: []
overview: Megido declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Megido
provider_slug: megido-io
scheme_count: 1
schemes:
- evidence: Send the key in the `Authorization` header; the examples read it from the `MEGIDO_API_KEY` environment variable.
  header: Authorization
  how_to_obtain: 'POST https://api.megido.io/v1/keys/request with JSON {"client_name": "..."} to receive a link, code, and device_code; then poll POST https://api.megido.io/v1/keys/token with JSON {"device_code": "..."} until a key is returned.'
  location: header
  name: Bearer
  type: http-bearer
slug: megido-io-authentication
source_filename: megido-io-authentication.yml
source_heading: Authentication Profile
source_url: https://megido.io/docs/api/quickstart.md
source_yaml: "generated: '2026-12-12'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://megido.io/docs/api/quickstart.md\nsources:\n- https://megido.io/docs/api/quickstart.md\n- https://megido.io/docs/api/quickstart\ndescription: Megido uses an API key sent as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Send the key in the `Authorization` header; the examples read it from the `MEGIDO_API_KEY` environment variable.\n  location: header\n  header: Authorization\n  how_to_obtain: 'POST https://api.megido.io/v1/keys/request with JSON {\"client_name\": \"...\"} to receive a link, code, and device_code; then poll\n    POST https://api.megido.io/v1/keys/token with JSON {\"device_code\": \"...\"} until a key is returned.'\ndocs: https://megido.io/docs/api/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/megido-io/authentication/megido-io-authentication.yml
summary_line: 1 scheme
tags:
- Market Research
- Artificial Intelligence
- Data
- Revenue
---
