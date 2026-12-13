---
anonymous_access: false
api_key_in: []
api_specs:
- filename: general-intelligence-openapi-generated.yml
  format: yaml
  label: General Intelligence API
  slug: general-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/general-intelligence/openapi/_ae-authored/general-intelligence-openapi-generated.yml
auth_types: []
description: Authentication for Cofounder API uses a company API key passed as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: General Intelligence Authentication
name_suffix: Authentication
oauth_flows: []
overview: General Intelligence declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: General Intelligence
provider_slug: general-intelligence
scheme_count: 1
schemes:
- evidence: 'curl -H "Authorization: Bearer $COFOUNDER_API_TOKEN " \ https://api.cofounder.co/cofounder-cli/v1/company'
  header: Authorization
  how_to_obtain: Create a company API key via the Cofounder UI, CLI, or API and set it in the COFOUNDER_API_TOKEN environment variable.
  location: header
  name: Authorization
  type: apiKey
slug: general-intelligence-authentication
source_filename: general-intelligence-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.cofounder.co/advanced/api-keys-and-scripting
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.cofounder.co/advanced/api-keys-and-scripting\nsources:\n- https://docs.cofounder.co/advanced/api-keys-and-scripting\n- https://docs.cto.cofounder.co/advanced/api-keys-and-scripting\n- https://docs.cofounder.co/get-started/quickstart\n- https://docs.cofounder.co/guide/managed-setup\ndescription: Authentication for Cofounder API uses a company API key passed as a Bearer token in the Authorization header.\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: 'curl -H \"Authorization: Bearer $COFOUNDER_API_TOKEN \" \\ https://api.cofounder.co/cofounder-cli/v1/company'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a company API key via the Cofounder UI, CLI, or API and set it in the COFOUNDER_API_TOKEN environment variable.\ndocs: https://docs.cofounder.co/advanced/api-keys-and-scripting\n"
source_yaml_url: https://artifacts.apis.io/general-intelligence/authentication/general-intelligence-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Agent Orchestration
- Business Automation
- No-Code
- New York
---
