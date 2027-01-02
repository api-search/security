---
anonymous_access: false
api_key_in: []
api_specs:
- filename: freya-openapi-generated.yml
  format: yaml
  label: Freya API
  slug: freya-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freya/openapi/_ae-authored/freya-openapi-generated.yml
auth_types: []
description: All Freya API endpoints require a **Bearer token** for authentication. Pass the token as a `Bearer` token in the `Authorization` header of every API request.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Freya Authentication
name_suffix: Authentication
oauth_flows: []
overview: Freya declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Freya
provider_slug: freya
scheme_count: 1
schemes:
- evidence: All Freya API endpoints require a **Bearer token** for authentication.
  header: Authorization
  how_to_obtain: Generate the token from the dashboard after creating a workspace.
  location: header
  name: Bearer
  type: http-bearer
slug: freya-authentication
source_filename: freya-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.freyavoice.ai/api-reference/authentication.md
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.freyavoice.ai/api-reference/authentication.md\nsources:\n- https://docs.freyavoice.ai/api-reference/authentication.md\n- https://docs.freyavoice.ai/api-reference/api-keys/list-api-keys.md\n- https://docs.freyavoice.ai/api-reference/api-keys/update-api-keys.md\n- https://docs.freyavoice.ai/api-reference/api-keys/create-api-key.md\ndescription: All Freya API endpoints require a **Bearer token** for authentication. Pass the token as a `Bearer` token in the `Authorization`\n  header of every API request.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: All Freya API endpoints require a **Bearer token** for authentication.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate the token from the dashboard after creating a workspace.\ndocs: https://docs.freyavoice.ai/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/freya/authentication/freya-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Voice
- Text-to-Speech
- Startups
---
