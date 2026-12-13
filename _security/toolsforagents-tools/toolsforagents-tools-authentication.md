---
anonymous_access: false
api_key_in: []
api_specs:
- filename: toolsforagents-tools-openapi-generated.yml
  format: yaml
  label: Tools for Agents API
  slug: toolsforagents-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsforagents-tools/openapi/_ae-authored/toolsforagents-tools-openapi-generated.yml
auth_types: []
description: Authentication uses a Bearer token sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Tools for Agents Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tools for Agents declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tools for Agents
provider_slug: toolsforagents-tools
scheme_count: 1
schemes:
- evidence: 'Authorization: Bearer sk_live_YOUR_KEY'
  header: Authorization
  how_to_obtain: Obtain the secret key (e.g., sk_live_…) by calling POST https://api.toolsforagents.tools/v1/register {}
  location: header
  name: Bearer
  type: http-bearer
slug: toolsforagents-tools-authentication
source_filename: toolsforagents-tools-authentication.yml
source_heading: Authentication Profile
source_url: https://toolsforagents.tools/docs
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://toolsforagents.tools/docs\nsources:\n- https://toolsforagents.tools/docs\ndescription: Authentication uses a Bearer token sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Authorization: Bearer sk_live_YOUR_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain the secret key (e.g., sk_live_…) by calling POST https://api.toolsforagents.tools/v1/register {}\ndocs: https://toolsforagents.tools/docs\n"
source_yaml_url: https://artifacts.apis.io/toolsforagents-tools/authentication/toolsforagents-tools-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Automation
- Orchestration
- Agents
- Tools
---
