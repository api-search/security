---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sciforium-chat-completions-api-openapi.yml
  format: yaml
  label: Sciforium Chat Completions API
  slug: sciforium-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sciforium/openapi/sciforium-chat-completions-api-openapi.yml
auth_types: []
description: Sciforium uses an API key passed as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sciforium Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sciforium declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sciforium
provider_slug: sciforium
scheme_count: 1
schemes:
- evidence: 'Include your API key in the `Authorization` header of every request:'
  header: Authorization
  how_to_obtain: Create an API key via the Sciforium console (see "Creating an API Key" page).
  location: header
  name: API Key
  type: http-bearer
slug: sciforium-authentication
source_filename: sciforium-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.sciforium.com/authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.sciforium.com/authentication.md\nsources:\n- https://docs.sciforium.com/authentication.md\n- https://docs.sciforium.com/creating-an-api-key.md\n- https://docs.sciforium.com/getting-started.md\n- https://docs.sciforium.com/quickstart.md\ndescription: Sciforium uses an API key passed as a Bearer token in the Authorization\n  header.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Include your API key in the `Authorization` header of every request:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key via the Sciforium console (see \"Creating an API\n    Key\" page).\nnote: No OAuth2, apiKey, or other authentication schemes are documented.\ndocs: https://docs.sciforium.com/authentication.md\ndocs_related:\n- https://docs.sciforium.com/creating-an-api-key.md\n- https://docs.sciforium.com/managing-keys.md\n"
source_yaml_url: https://artifacts.apis.io/sciforium/authentication/sciforium-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Inference
- Generative AI
- GPU Cloud
- OpenAI-Compatible
- Machine Learning
---
