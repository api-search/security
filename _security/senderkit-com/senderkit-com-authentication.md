---
anonymous_access: false
api_key_in: []
api_specs:
- filename: senderkit-com-context-api-openapi.yml
  format: yaml
  label: SenderKit Context API
  slug: senderkit-com-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senderkit-com/openapi/senderkit-com-context-api-openapi.yml
- filename: senderkit-com-inbound-api-openapi.yml
  format: yaml
  label: SenderKit Inbound API
  slug: senderkit-com-inbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senderkit-com/openapi/senderkit-com-inbound-api-openapi.yml
- filename: senderkit-com-messages-api-openapi.yml
  format: yaml
  label: SenderKit Messages API
  slug: senderkit-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senderkit-com/openapi/senderkit-com-messages-api-openapi.yml
- filename: senderkit-com-send-api-openapi.yml
  format: yaml
  label: SenderKit Send API
  slug: senderkit-com-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senderkit-com/openapi/senderkit-com-send-api-openapi.yml
- filename: senderkit-com-templates-api-openapi.yml
  format: yaml
  label: SenderKit Templates API
  slug: senderkit-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senderkit-com/openapi/senderkit-com-templates-api-openapi.yml
auth_types: []
description: Authentication uses an API key passed as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SenderKit Authentication
name_suffix: Authentication
oauth_flows: []
overview: SenderKit declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SenderKit
provider_slug: senderkit-com
scheme_count: 1
schemes:
- evidence: 'Every request to the SenderKit API authenticates with an API key passed as a Bearer token:'
  header: Authorization
  how_to_obtain: Create keys in the dashboard; the plaintext secret is shown once at creation and can be read from the SENDERKIT_API_KEY environment variable.
  location: header
  name: Bearer
  scopes:
  - read
  - send
  - cancel
  - inbound
  type: http-bearer
slug: senderkit-com-authentication
source_filename: senderkit-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.senderkit.com/authentication.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.senderkit.com/authentication.md\nsources:\n- https://docs.senderkit.com/authentication.md\n- https://docs.senderkit.com/guides/supabase-auth-emails.md\n- https://docs.senderkit.com/quickstart.md\n- https://docs.senderkit.com/mcp/quickstart.md\ndescription: Authentication uses an API key passed as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Every request to the SenderKit API authenticates with an API key passed as a Bearer token:'\n  location: header\n  header: Authorization\n  scopes:\n  - read\n  - send\n  - cancel\n  - inbound\n  how_to_obtain: Create keys in the dashboard; the plaintext secret is shown once at creation and can be read from the SENDERKIT_API_KEY environment\n    variable.\nnote: No OAuth flows, API key, http-basic, or other schemes are documented.\ndocs: https://docs.senderkit.com/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/senderkit-com/authentication/senderkit-com-authentication.yml
summary_line: 1 scheme
tags:
- Messaging
- Email
- SMS
- Push
---
