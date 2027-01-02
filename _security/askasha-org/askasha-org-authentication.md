---
anonymous_access: false
api_key_in: []
api_specs:
- filename: askasha-org-a2a-api-openapi.yml
  format: yaml
  label: Asha A2A API
  slug: askasha-org-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-a2a-api-openapi.yml
- filename: askasha-org-agent-knowledge-api-openapi.yml
  format: yaml
  label: Asha Agent knowledge API
  slug: askasha-org-agent-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-agent-knowledge-api-openapi.yml
- filename: askasha-org-anthropic-compatible-api-openapi.yml
  format: yaml
  label: Asha Anthropic Compatible API
  slug: askasha-org-anthropic-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-anthropic-compatible-api-openapi.yml
- filename: askasha-org-audit-api-openapi.yml
  format: yaml
  label: Asha Audit API
  slug: askasha-org-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-audit-api-openapi.yml
- filename: askasha-org-baa-api-openapi.yml
  format: yaml
  label: Asha BAA API
  slug: askasha-org-baa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-baa-api-openapi.yml
- filename: askasha-org-benchmarks-api-openapi.yml
  format: yaml
  label: Asha Benchmarks API
  slug: askasha-org-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-benchmarks-api-openapi.yml
- filename: askasha-org-clinical-tools-api-openapi.yml
  format: yaml
  label: Asha Clinical tools API
  slug: askasha-org-clinical-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-clinical-tools-api-openapi.yml
- filename: askasha-org-discovery-api-openapi.yml
  format: yaml
  label: Asha Discovery API
  slug: askasha-org-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-discovery-api-openapi.yml
- filename: askasha-org-falsification-api-openapi.yml
  format: yaml
  label: Asha Falsification API
  slug: askasha-org-falsification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-falsification-api-openapi.yml
- filename: askasha-org-keys-and-billing-api-openapi.yml
  format: yaml
  label: Asha Keys and billing API
  slug: askasha-org-keys-and-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-keys-and-billing-api-openapi.yml
- filename: askasha-org-migration-api-openapi.yml
  format: yaml
  label: Asha Migration API
  slug: askasha-org-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-migration-api-openapi.yml
- filename: askasha-org-openai-compatible-api-openapi.yml
  format: yaml
  label: Asha Open AI Compatible API
  slug: askasha-org-openai-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-openai-compatible-api-openapi.yml
auth_types: []
description: Authentication and keys
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Asha Authentication
name_suffix: Authentication
oauth_flows: []
overview: Asha declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Asha
provider_slug: askasha-org
scheme_count: 1
schemes:
- evidence: Keys are Bearer tokens with the prefix dnai_a2a_.
  header: Authorization
  how_to_obtain: Create a key via POST /api/a2a/signup
  location: header
  name: Bearer token
  type: http-bearer
slug: askasha-org-authentication
source_filename: askasha-org-authentication.yml
source_heading: Authentication Profile
source_url: https://askasha.org/developers/docs/authentication
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://askasha.org/developers/docs/authentication\nsources:\n- https://askasha.org/developers/docs/authentication\n- https://askasha.org/developers/\ndescription: Authentication and keys\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Keys are Bearer tokens with the prefix dnai_a2a_.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key via POST /api/a2a/signup\ndocs: https://askasha.org/developers/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/askasha-org/authentication/askasha-org-authentication.yml
summary_line: 1 scheme
tags:
- AI health
- Consumer Health
- Medical AI
- Health chatbot
- Clinical Support
- A2A
- OpenAI-Compatible
- Clinical Decision Support
---
