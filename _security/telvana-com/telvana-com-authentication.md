---
anonymous_access: false
api_key_in: []
api_specs:
- filename: telvana-com-agents-api-openapi.yml
  format: yaml
  label: Telvana Agents API
  slug: telvana-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-agents-api-openapi.yml
- filename: telvana-com-conversations-api-openapi.yml
  format: yaml
  label: Telvana Conversations API
  slug: telvana-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-conversations-api-openapi.yml
- filename: telvana-com-knowledge-bases-api-openapi.yml
  format: yaml
  label: Telvana Knowledge Bases API
  slug: telvana-com-knowledge-bases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-knowledge-bases-api-openapi.yml
- filename: telvana-com-outbound-api-openapi.yml
  format: yaml
  label: Telvana Outbound API
  slug: telvana-com-outbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-outbound-api-openapi.yml
- filename: telvana-com-sms-api-openapi.yml
  format: yaml
  label: Telvana SMS API
  slug: telvana-com-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-sms-api-openapi.yml
- filename: telvana-com-tags-api-openapi.yml
  format: yaml
  label: Telvana Tags API
  slug: telvana-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-tags-api-openapi.yml
- filename: telvana-com-webhooks-api-openapi.yml
  format: yaml
  label: Telvana Webhooks API
  slug: telvana-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-webhooks-api-openapi.yml
auth_types: []
description: Every request to the Telvana API carries a workspace API key in the x-api-key header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Telvana Authentication
name_suffix: Authentication
oauth_flows: []
overview: Telvana declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Telvana
provider_slug: telvana-com
scheme_count: 1
schemes:
- evidence: Every request to the Telvana API carries a workspace API key in the x-api-key header.
  header: x-api-key
  how_to_obtain: Sign in at app.telvana.com, open Settings → API Keys, choose Create API Key, copy the key from the dialog.
  location: header
  name: Workspace API Key
  type: apiKey
slug: telvana-com-authentication
source_filename: telvana-com-authentication.yml
source_heading: Authentication Profile
source_url: https://telvana.com/docs/authentication
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://telvana.com/docs/authentication\nsources:\n- https://telvana.com/docs/authentication\n- https://telvana.com/docs/quickstart\n- https://telvana.com/docs\ndescription: Every request to the Telvana API carries a workspace API key in the x-api-key header.\nschemes:\n- type: apiKey\n  name: Workspace API Key\n  evidence: Every request to the Telvana API carries a workspace API key in the x-api-key header.\n  location: header\n  header: x-api-key\n  how_to_obtain: Sign in at app.telvana.com, open Settings → API Keys, choose Create API Key, copy the key from the dialog.\nnote: No other authentication methods (OAuth, http-bearer, etc.) are documented on the provided pages.\ndocs: https://telvana.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/telvana-com/authentication/telvana-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Contact Center
- Voice
- SMS
- Web Chat
---
