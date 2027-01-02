---
anonymous_access: false
api_key_in: []
api_specs:
- filename: 88agents-co-openapi-generated.yml
  format: yaml
  label: 88Agents API
  slug: 88agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/88agents-co/openapi/_ae-authored/88agents-co-openapi-generated.yml
auth_types:
- http-bearer
description: Authentication methods for 88Agents API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: 88Agents Authentication
name_suffix: Authentication
oauth_flows: []
overview: 88Agents secures its APIs with http-bearer across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: 88Agents
provider_slug: 88agents-co
scheme_count: 1
schemes:
- evidence: 'Using Tokens Include your API token in the Authorization header:'
  header: Authorization
  how_to_obtain: Go to User Settings → API Tokens, enter a descriptive name, click Create Token, then copy the token shown once.
  location: header
  name: Bearer
  type: http-bearer
slug: 88agents-co-authentication
source_filename: 88agents-co-authentication.yml
source_heading: Authentication Profile
source_url: https://www.88agents.co/docs/workspaces/integrations/
source_yaml: "generated: '2026-12-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.88agents.co/docs/workspaces/integrations/\nsources:\n- https://www.88agents.co/docs/workspaces/integrations/\n- https://www.88agents.co/docs/user/api-tokens/\n- https://www.88agents.co/docs/quickstart/\ndescription: Authentication methods for 88Agents API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Using Tokens Include your API token in the Authorization header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Go to User Settings → API Tokens, enter a descriptive name, click Create Token, then copy the token shown once.\ndocs: https://www.88agents.co/docs/workspaces/integrations/\n"
source_yaml_url: https://artifacts.apis.io/88agents-co/authentication/88agents-co-authentication.yml
summary_line: http-bearer · 1 scheme
tags:
- Chatbots
- AI agents
- Multi-channel
- Model choice
- Knowledge sources
- Australia
---
