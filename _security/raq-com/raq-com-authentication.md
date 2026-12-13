---
anonymous_access: false
api_key_in: []
api_specs:
- filename: raq-com-openapi-generated.yml
  format: yaml
  label: Raq API
  slug: raq-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raq-com/openapi/_ae-authored/raq-com-openapi-generated.yml
auth_types: []
description: Authentication methods as described on the page.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Raq Authentication
name_suffix: Authentication
oauth_flows: []
overview: Raq declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Raq
provider_slug: raq-com
scheme_count: 2
schemes:
- evidence: 'Authentication: OAuth, handled by the AI app. The person signs in through their own browser.'
  how_to_obtain: Handled by the AI app; the user signs in through their own browser.
  name: OAuth
  type: oauth2
- evidence: Put a token from a connect link, or one the person chooses to give you, straight into the connector as a Bearer Authorization header, and never repeat it in the chat.
  header: Authorization
  how_to_obtain: Use a connect link or create a token in Settings → AI Connections and supply it as a Bearer Authorization header.
  location: header
  name: Bearer token
  type: http-bearer
slug: raq-com-authentication
source_filename: raq-com-authentication.yml
source_heading: Authentication Profile
source_url: https://raq.com/agent-start.txt
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://raq.com/agent-start.txt\nsources:\n- https://raq.com/agent-start.txt\ndescription: Authentication methods as described on the page.\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: 'Authentication: OAuth, handled by the AI app. The person signs in through their own browser.'\n  how_to_obtain: Handled by the AI app; the user signs in through their own browser.\n- type: http-bearer\n  name: Bearer token\n  evidence: Put a token from a connect link, or one the person chooses to give you, straight into the connector as a Bearer Authorization header,\n    and never repeat it in the chat.\n  location: header\n  header: Authorization\n  how_to_obtain: Use a connect link or create a token in Settings → AI Connections and supply it as a Bearer Authorization header.\ndocs: https://raq.com/agent-start.txt\n"
source_yaml_url: https://artifacts.apis.io/raq-com/authentication/raq-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Automation
- Workspace
- Tools
- Integration
---
