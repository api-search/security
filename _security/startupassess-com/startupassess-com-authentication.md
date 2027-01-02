---
anonymous_access: false
api_key_in: []
api_specs:
- filename: startupassess-com-openapi-generated.yml
  format: yaml
  label: Startup Assess API
  slug: startupassess-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startupassess-com/openapi/_ae-authored/startupassess-com-openapi-generated.yml
auth_types:
- http-bearer
description: Authentication for the Startup Assess MCP API uses a bearer token passed in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Startup Assess Authentication
name_suffix: Authentication
oauth_flows: []
overview: Startup Assess secures its APIs with http-bearer across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Startup Assess
provider_slug: startupassess-com
scheme_count: 1
schemes:
- evidence: Copy the token that appears – it starts with mcp_ and is shown only once
  header: Authorization
  how_to_obtain: Create token in Profile → AI assistant access → Create token
  location: header
  name: MCP token
  type: http-bearer
slug: startupassess-com-authentication
source_filename: startupassess-com-authentication.yml
source_heading: Authentication Profile
source_url: https://startupassess.com/help/getting-started/create-your-first-assessment/
source_yaml: "generated: '2026-12-31'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://startupassess.com/help/getting-started/create-your-first-assessment/\nsources:\n- https://startupassess.com/help/getting-started/create-your-first-assessment/\n- https://startupassess.com/help/getting-started/\n- https://startupassess.com/help/getting-started/the-score-explained/\n- https://startupassess.com/help/getting-started/use-ai-assistant/\ndescription: Authentication for the Startup Assess MCP API uses a bearer token passed in the Authorization header.\nschemes:\n- type: http-bearer\n  name: MCP token\n  evidence: Copy the token that appears – it starts with mcp_ and is shown only once\n  location: header\n  header: Authorization\n  how_to_obtain: Create token in Profile → AI assistant access → Create token\ndocs: https://startupassess.com/help/getting-started/create-your-first-assessment/\n"
source_yaml_url: https://artifacts.apis.io/startupassess-com/authentication/startupassess-com-authentication.yml
summary_line: http-bearer · 1 scheme
tags:
- self‑assessment
- startup analytics
---
