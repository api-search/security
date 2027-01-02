---
anonymous_access: false
api_key_in: []
api_specs:
- filename: machinerelations-ai-categories-api-openapi.yml
  format: yaml
  label: Machine Relations Categories API
  slug: machinerelations-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-categories-api-openapi.yml
- filename: machinerelations-ai-domains-api-openapi.yml
  format: yaml
  label: Machine Relations Domains API
  slug: machinerelations-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-domains-api-openapi.yml
- filename: machinerelations-ai-engines-api-openapi.yml
  format: yaml
  label: Machine Relations Engines API
  slug: machinerelations-ai-engines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-engines-api-openapi.yml
- filename: machinerelations-ai-machine-relations-index-api-api-openapi.yml
  format: yaml
  label: Machine Relations Index API
  slug: machinerelations-ai-machine-relations-index-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-machine-relations-index-api-api-openapi.yml
- filename: machinerelations-ai-fidelity-api-openapi.yml
  format: yaml
  label: Machine Relations Fidelity API
  slug: machinerelations-ai-fidelity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-fidelity-api-openapi.yml
- filename: machinerelations-ai-engine-changes-api-openapi.yml
  format: yaml
  label: Machine Relations Engine Changes API
  slug: machinerelations-ai-engine-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-engine-changes-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Machine Relations Authentication
name_suffix: Authentication
oauth_flows: []
overview: Machine Relations declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Machine Relations
provider_slug: machinerelations-ai
scheme_count: 1
schemes:
- applies_to:
  - https://machinerelations.ai/api/mri/v2
  - https://machinerelations.ai/mcp
  - https://machinerelations.ai/docs/mcp
  description: No authentication. Requests are sent with no Authorization header.
  evidence: None. The API and the MCP server are public and read-only, so there are no accounts or keys to issue, and no operation in the OpenAPI document declares a security requirement.
  name: none
slug: machinerelations-ai-authentication
source_filename: machinerelations-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://machinerelations.ai/developers\n- https://machinerelations.ai/auth.md\n- openapi/_original/machinerelations-ai-openapi.json\ndocs: https://machinerelations.ai/developers#authentication\nsummary:\n  types: []\n  auth_required: false\n  note: 'Public, read-only surface. The OpenAPI document declares security: [] at the top level and no securitySchemes.'\nschemes:\n- name: none\n  description: No authentication. Requests are sent with no Authorization header.\n  evidence: None. The API and the MCP server are public and read-only, so there are no accounts or keys to issue,\n    and no operation in the OpenAPI document declares a security requirement.\n  applies_to:\n  - https://machinerelations.ai/api/mri/v2\n  - https://machinerelations.ai/mcp\n  - https://machinerelations.ai/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/machinerelations-ai/authentication/machinerelations-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Research
- Marketing
- Citations
- Machine-Relations
- Answer Engines
- Open Data
- MCP
---
