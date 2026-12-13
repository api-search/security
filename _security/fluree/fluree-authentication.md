---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fluree-openapi-generated.yml
  format: yaml
  label: Fluree API
  slug: fluree-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluree/openapi/_ae-authored/fluree-openapi-generated.yml
auth_types: []
description: Fluree uses Bearer tokens sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Fluree Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fluree declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Fluree
provider_slug: fluree
scheme_count: 1
schemes:
- evidence: 'The token is saved in `.fluree/config.toml` and will be sent as a `Authorization: Bearer` header on subsequent remote operations (`fetch`, `pull`, `push`, `query --remote`, etc.).'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
slug: fluree-authentication
source_filename: fluree-authentication.yml
source_heading: Authentication Profile
source_url: https://labs.flur.ee/docs/db/security/authentication.md
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://labs.flur.ee/docs/db/security/authentication.md\nsources:\n- https://labs.flur.ee/docs/db/security/authentication.md\n- https://labs.flur.ee/docs/db/cli/token.md\n- https://labs.flur.ee/docs/db/cli/auth.md\n- https://labs.flur.ee/docs/db/design/auth-contract.md\ndescription: Fluree uses Bearer tokens sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'The token is saved in `.fluree/config.toml` and will be sent as a `Authorization: Bearer` header on subsequent remote operations\n    (`fetch`, `pull`, `push`, `query --remote`, etc.).'\n  location: header\n  header: Authorization\ndocs: https://labs.flur.ee/docs/db/security/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/fluree/authentication/fluree-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Knowledge Graph
- Data Integrity
- Enterprise
---
