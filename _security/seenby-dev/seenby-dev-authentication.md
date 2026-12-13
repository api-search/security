---
anonymous_access: false
api_key_in: []
api_specs:
- filename: seenby-dev-openapi-openapi.json
  format: json
  label: Seenby Analytics API Openapi API
  slug: seenby-analytics-api-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenby-dev/openapi/_original/seenby-dev-openapi-openapi.json
auth_types: []
description: Seenby uses an opaque API key (read_key) sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Seenby Analytics Authentication
name_suffix: Authentication
oauth_flows: []
overview: Seenby Analytics declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Seenby Analytics
provider_slug: seenby-dev
scheme_count: 1
schemes:
- evidence: 'read_key is in the dashboard link. A program sends it as `Authorization: Bearer READ_KEY`.'
  header: Authorization
  how_to_obtain: Returned in the JSON response when creating a site via POST https://seenby.dev/v1/sites.
  location: header
  name: read_key
  type: http-bearer
slug: seenby-dev-authentication
source_filename: seenby-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://seenby.dev/docs/keys.md
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://seenby.dev/docs/keys.md\nsources:\n- https://seenby.dev/docs/keys.md\n- https://seenby.dev/auth.md\n- https://seenby.dev/docs/keys\n- https://seenby.dev/docs.md\ndescription: Seenby uses an opaque API key (read_key) sent as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: read_key\n  evidence: 'read_key is in the dashboard link. A program sends it as `Authorization: Bearer READ_KEY`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Returned in the JSON response when creating a site via POST https://seenby.dev/v1/sites.\nnote: The ingest_key is used for HMAC signing of robot reads via the x-seenby-signature header, but it is not an authentication scheme for API\n  calls.\ndocs: https://seenby.dev/docs/keys.md\n"
source_yaml_url: https://artifacts.apis.io/seenby-dev/authentication/seenby-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Analytics
- Web Analytics
- Artificial Intelligence
- Privacy
---
