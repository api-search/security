---
anonymous_access: false
api_key_in: []
api_specs:
- filename: decisionterrain-openapi-generated.yml
  format: yaml
  label: Decision Terrain API
  slug: decisionterrain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionterrain/openapi/_ae-authored/decisionterrain-openapi-generated.yml
auth_types: []
description: Authentication methods for Decision Terrain APIs
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Decision Terrain Authentication
name_suffix: Authentication
oauth_flows: []
overview: Decision Terrain declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Decision Terrain
provider_slug: decisionterrain
scheme_count: 1
schemes:
- evidence: 'Send X-Api-Key: <service_credential> to REST. Remote MCP also accepts Authorization: Bearer <service_credential> .'
  header: Authorization
  how_to_obtain: Organization administrator issues a service credential (token beginning dt_svc_) via the Service Credentials UI.
  location: header
  name: Authorization
  type: http-bearer
slug: decisionterrain-authentication
source_filename: decisionterrain-authentication.yml
source_heading: Authentication Profile
source_url: https://decisionterrain.com/docs/guides/secrets-and-credentials
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://decisionterrain.com/docs/guides/secrets-and-credentials\nsources:\n- https://decisionterrain.com/docs/guides/secrets-and-credentials\n- https://decisionterrain.com/docs/developers/service-credentials\n- https://decisionterrain.com/docs/developers/quickstart\n- https://decisionterrain.com/docs/developers/configuration-and-schedules\ndescription: Authentication methods for Decision Terrain APIs\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'Send X-Api-Key: <service_credential> to REST. Remote MCP also accepts Authorization: Bearer <service_credential> .'\n  location: header\n  header: Authorization\n  how_to_obtain: Organization administrator issues a service credential (token beginning dt_svc_) via the Service Credentials UI.\ndocs: https://decisionterrain.com/docs/guides/secrets-and-credentials\nnote: 1 extracted row(s) were dropped because their quote\
  \ was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/decisionterrain/authentication/decisionterrain-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Enterprise
- Government
- Auditable
- Integration
---
