---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vespper-docx-api-openapi.yml
  format: yaml
  label: Vespper Docx API
  slug: vespper-docx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vespper/openapi/vespper-docx-api-openapi.yml
auth_types: []
description: Vespper uses an API key that is sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vespper Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vespper declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vespper
provider_slug: vespper
scheme_count: 1
schemes:
- evidence: 'headers: { Authorization: client.authorizationHeader }'
  how_to_obtain: Create a key on the API keys page (https://app.vespper.com/keys).
  location: header
  name: Authorization
  type: apiKey
slug: vespper-authentication
source_filename: vespper-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.vespper.com/quickstart.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.vespper.com/quickstart.md\nsources:\n- https://docs.vespper.com/quickstart.md\n- https://docs.vespper.com/quickstart\ndescription: Vespper uses an API key that is sent in the Authorization header.\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: 'headers: { Authorization: client.authorizationHeader }'\n  location: header\n  how_to_obtain: Create a key on the API keys page (https://app.vespper.com/keys).\ndocs: https://docs.vespper.com/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/vespper/authentication/vespper-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Documents
- Microsoft Word
- DOCX
- MCP
- AI Agents
- Document Editing
- Tracked Changes
---
