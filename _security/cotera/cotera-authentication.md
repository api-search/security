---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cotera-openapi-generated.yml
  format: yaml
  label: Cotera API
  slug: cotera-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cotera/openapi/_ae-authored/cotera-openapi-generated.yml
auth_types: []
description: Authentication for Cotera API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Cotera Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cotera declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Cotera
provider_slug: cotera
scheme_count: 1
schemes:
- evidence: 'Send it as a Bearer token:'
  header: Authorization
  how_to_obtain: In Cotera, open Settings → API Keys and create a key ( sk_… ). The key carries your user's org access.
  location: header
  name: Bearer
  type: http-bearer
slug: cotera-authentication
source_filename: cotera-authentication.yml
source_heading: Authentication Profile
source_url: https://cotera.co/docs/deploy/run-via-api
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://cotera.co/docs/deploy/run-via-api\nsources:\n- https://cotera.co/docs/deploy/run-via-api\n- https://cotera.co/docs/quickstart.md\n- https://cotera.co/docs/quickstart\n- https://cotera.co/docs/guides/datasets/getting-started\ndescription: Authentication for Cotera API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send it as a Bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: In Cotera, open Settings → API Keys and create a key ( sk_… ). The key carries your user's org access.\nnote: No OAuth2, apiKey, or other authentication schemes are documented on the provided pages.\ndocs: https://cotera.co/docs/deploy/run-via-api\n"
source_yaml_url: https://artifacts.apis.io/cotera/authentication/cotera-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Automation
- Enterprise
- No-Code
---
